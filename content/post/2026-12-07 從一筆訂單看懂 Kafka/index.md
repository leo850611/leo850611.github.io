---
title: "從一筆訂單看懂 Kafka"
date: 2026-12-07T00:00:00+08:00
lastmod: 2026-12-08T00:00:00+08:00
slug: kafka-order-processing
categories:
    - Programming
tags:
    - Kafka
image: kafka-order-cover.png
draft: false
---

### 情境

訂單建立後，付款服務要扣款，通知服務要寄出訂單成立通知。訂單服務把事件寫入 Kafka，兩個服務就能按各自的進度讀取。就算通知服務暫時離線，付款仍能繼續，通知服務恢復後再接著讀。

接下來用訂單 `A1001`，看看事件如何分區、由不同服務讀取，以及處理失敗時怎麼重試。

訂單服務建立訂單後，把 `OrderCreated`（訂單已建立）寫入 Kafka 的 `order-events`。付款服務讀到它就去扣款，通知服務讀到同一筆事件就寄出訂單成立通知。

扣款成功後，付款服務把 `OrderPaid`（付款已完成）寫入同一個 Topic。通知服務讀到它，就寄出付款成功通知。

### Producer、Topic、Broker、Consumer

- **Producer（生產者）** 負責寫入事件。例如訂單服務會寫入 `OrderCreated`。
- **Topic（主題）** 是存放某一類事件的地方。`order-events` 裡放的是訂單事件。
- **Broker** 是 Kafka 叢集中的伺服器，負責儲存資料並處理讀寫請求。
- **Consumer（消費者）** 負責讀取事件。付款服務讀取 `OrderCreated` 時是 Consumer，寫入 `OrderPaid` 時是 Producer。

### Partition 與 Message Key

在 Kafka 裡，一個 Topic 由一個或多個 **Partition（分區）** 組成。每筆事件會寫入其中一個分區，各分區按自己的寫入順序保存事件。

![Kafbat UI 的 order-events Topic 示意圖。上方顯示 3 個分區與複寫因子 3，下方表格列出分區 0、1、2。](kafbat-order-events-overview.png)

以 `order-events` 為例，假設它有三個分區，編號是 0、1、2。不同分區可以平行讀取，讓多個 Consumer 同時處理訂單事件。

如果想照順序讀到 `A1001` 的訂單建立和付款結果，可以讓兩個服務在寫入事件時，都用 `orderId` 的值 `A1001` 當作 Kafka 訊息的 **Key**。

只要兩邊用相同的 Key 編碼和雜湊規則，且分區數固定，同一個 Key 就會算到同一個分區。假設算到 Partition 1，Consumer 就能沿著這個分區的寫入順序，先讀到 `OrderCreated`，再讀到 `OrderPaid`。不同的 Kafka 客戶端可能採用不同的預設雜湊方式，混用時要確認兩邊設定一致。

| 分區方式 | 怎麼選分區 |
| --- | --- |
| 依 Key 雜湊（Hash） | 用 Key 算出要寫入的分區。本文用 `orderId`，把同一筆訂單的事件放在一起。 |
| 輪詢（Round Robin） | 依序把事件寫入不同分區，例如 `0 → 1 → 2 → 0`。 |
| 直接指定分區 | 指定事件要寫入哪個分區，例如 Partition 2。 |
| 自訂 Partitioner | 由應用程式依自己的規則選擇分區。 |

以 `OrderCreated` 為例，Key 是 `A1001`，**Value（內容）** 可以包含事件 ID、事件類型、訂單編號和金額。在本文的 Key 雜湊策略下，Producer 用 Key 計算分區，Consumer 從 Value 取得處理訂單需要的資料。

如果 `order-events` 從 3 個分區擴成 6 個，同一個 Key 算出的分區也可能變動。`A1001` 的後續事件可能寫入另一個分區，先前寫入的事件仍留在原來的位置。新舊事件分散在不同分區後，Consumer 可能先讀到 `OrderPaid`，才讀到 `OrderCreated`。

### Replication

Kafka 可以把每個分區的資料複寫到不同 Broker。這個機制叫 **Replication（複寫）**。假設有三台 Broker，`order-events` 的 **Replication Factor（複寫因子）** 設為 3，每個分區就有三份 **Replica（副本）**，分別放在三台 Broker 上。

以 Partition 1 為例，其中一份是 **Leader**，負責接收寫入。預設情況下，Consumer 也會從 Leader 讀取。另兩份 **Follower** 會從 Leader 複寫資料。Leader 所在的 Broker 掛掉時，只要還有符合資格的副本，Kafka 就可以選出新的 Leader，讓 `A1001` 的事件繼續被讀取。

注意這裡的兩個 3 意思不同：分區數是 `order-events` 有幾個分區，複寫因子是每個分區存幾份。

### Consumer Group

付款服務和通知服務各自使用一個 **Consumer Group（消費者群組）**，都訂閱 `order-events`。即使付款群組已經讀過 `A1001` 的 `OrderCreated`，通知群組仍可按照自己的進度讀到這筆事件。

| Consumer Group | 讀到 `OrderCreated` | 讀到 `OrderPaid` |
| --- | --- | --- |
| `payment-service` | 發起扣款 | 略過 |
| `notification-service` | 寄出訂單成立通知 | 寄出付款成功通知 |

同一個群組可以有多個實例一起工作，每個分區同一時間只會分配給群組內的一個實例。例如付款服務開了 4 個實例，都使用 `payment-service`，Kafka 會把 3 個分區分給其中 3 個實例，剩下 1 個實例暫時分不到分區。

### Offset

**Offset** 是事件在分區裡的位置。假設 `A1001` 的 `OrderCreated` 位於 Partition 1、Offset 41。付款群組上次提交的 Offset 是 41，代表下次要從 Offset 41 開始讀，這筆事件尚未被標記為處理完成。處理完這筆事件後，付款群組可以提交 Offset 42，記下下次要從 42 繼續讀。通知群組在同一個分區也有自己的提交進度。

如果付款服務在提交 Offset 42 前當機，重啟或由其他實例接手時，就會從上次提交的 41 重讀。如果當機前已經提交 42，就會從 42 繼續讀。

### At-most-once、At-least-once、Exactly-once

以下三種情境都由服務在指定的時點提交 Offset。

| 處理語意 | 拿 `A1001` 當例子 |
| --- | --- |
| **At-most-once（最多一次）** | 先提交 Offset，再扣款。如果提交成功後、扣款前當機，重啟後就會跳過這筆事件，訂單可能漏扣。 |
| **At-least-once（至少一次）** | 先扣款，接著寫入 `OrderPaid`，確認寫入成功後才提交 Offset。如果提交前當機，付款群組可能重讀這筆事件，再次請求扣款。 |
| **Exactly-once（恰好一次）** | 這裡用另一種寄信做法當例子。通知服務讀取 `OrderPaid` 後，用同一筆 Kafka 交易寫入 `NotificationRequested` 並提交 Offset。若交易中止，輸出和 Offset 都不會提交。服務回到已提交的 Offset 後，可以重新處理這筆事件。 |

在這個例子裡，對同一分區、同一 Offset 的輸入，只會有一份成功提交的輸出。如果上游把同一筆事件連同原本的事件 ID 寫入同一分區兩次，兩筆事件會各占一個 Offset，仍可能各產生一筆輸出。

負責寄信的下游 Consumer 設定 `isolation.level=read_committed`，讀到已提交的 `NotificationRequested` 後才寄信。寄信本身在 Kafka 交易範圍之外。

### 實務：避免重複扣款

外部金流的扣款也在 Kafka 交易範圍之外。如果金流支援 **冪等鍵（idempotency key）**，重試同一次付款時就帶上原本的鍵，金流可以用它辨識已經扣過的款項。

付款服務每次讀到 `OrderCreated`，都先用事件 ID 查 `paymentAttemptId`。查得到就沿用，查不到就在資料庫建立一筆付款嘗試。確認 `paymentAttemptId` 已保存後，才用它當冪等鍵呼叫金流。

分區重新分配時，新實例可能接手尚未提交 Offset 的事件，而舊實例還在處理它。資料庫對事件 ID 設唯一限制，如果另一個實例已先建立紀錄，這次寫入就會失敗，付款服務改查回已保存的 `paymentAttemptId`。

如果使用者換付款方式並重新付款，就由另一筆事件觸發新的付款嘗試，取得新的 `paymentAttemptId`。要驗證重複收到同一事件時會沿用原本的鍵，可以把同一筆 `OrderCreated` 寫入 `order-events` 兩次，保留相同的事件 ID。等兩筆事件都處理完，確認兩次都使用同一個 `paymentAttemptId`，而金流只扣了一次。

如果付款服務寫入 `OrderPaid` 後、提交 Offset 前當機，重試時仍可能再寫入一筆 `OrderPaid`。每次寫入都帶上原本的 `paymentAttemptId`，讓通知服務查這次付款的成功通知是否已寄出。如果信已寄出，但服務在記錄寄送結果前當機，重試仍可能再寄一封。

### Retry Topic、指數退避與死信 Topic

回到開頭由通知服務直接寄信的做法。`A1001` 已經付款成功，但通知服務讀到 `OrderPaid` 時，寄信服務剛好掛了。這時可以把待寄的通知交給重試 Consumer，晚一點再試。

1. **Retry Topic（重試 Topic）**。通知服務把事件寫入 `order-notification.retry`，由重試 Consumer 讀取並安排重試。確認寫入成功後，通知群組才提交 `order-events` 該分區的 Offset。如果先提交、還沒寫入重試 Topic 就當機，可能漏掉這筆通知。若寫入後、提交前當機，重啟後可能再寫一筆重試事件。
2. **Exponential Backoff（指數退避）**。第一次可以等 1 秒再寄，還是失敗就等 2 秒，再失敗就等 4 秒、8 秒。每次等待加倍，讓還在故障的寄信服務少接一些請求。寄送成功後，重試 Consumer 就提交重試 Topic 該分區的 Offset。
3. **Dead Letter Topic（死信 Topic）**。達到嘗試上限後，重試 Consumer 把事件寫入 `order-notification.deadletter`，確認寫入成功後再提交重試 Topic 的 Offset。值班人員可以查到哪一筆通知失敗，再決定是否補寄。

Retry Topic 負責存放待重試的事件，等待多久、何時再試，由 Consumer 或框架安排。把失敗事件移到 Retry Topic 後，後續事件可以繼續處理。例如 `A1001` 的通知還在等重試，後來訂單的通知就可能先寄出。如果業務在意處理順序，就要考慮是否接受這個取捨。

### A1001 的事件流程

![A1001 的訂單事件流程圖。OrderCreated 寫入 order-events Topic 的 Partition 1，付款與通知群組依各自的 Offset 讀取。付款群組用事件 ID 取得 paymentAttemptId，拿它當冪等鍵呼叫外部金流，再把 OrderPaid 寫入同一分區，確認寫入成功後才提交 Offset。通知群組處理 OrderPaid 時，先用 paymentAttemptId 查是否已寄。寄送失敗時，事件寫入 order-notification.retry，由重試 Consumer 依 1、2、4、8 秒退避再寄。寄送成功就提交重試 Topic 的 Offset；達到上限仍失敗，就寫入 order-notification.deadletter。](kafka-order-flow.png)

如果 `A1001` 顯示已付款卻一直沒收到信，可以先查 `OrderPaid` 有沒有寫入 `order-events`，再看通知群組在該分區已提交的 Offset。如果通知已交給重試流程，就比對重試群組提交的 Offset 和寄送紀錄，再查死信 Topic 是否已有這筆通知。

### 小結

回頭看 `A1001`，訂單編號用來選分區，Kafka 在分區內保留寫入順序。付款與通知群組各自讀取事件，並用提交的 Offset 記錄下次從哪裡開始讀。事件 ID 用來查回原本的 `paymentAttemptId`。`paymentAttemptId` 是金流的冪等鍵，也讓通知服務能辨識同一次付款的成功通知。重試達到上限後，可以到死信 Topic 查失敗的通知。

---

### Reference

> [Apache Kafka Producer Configs](https://kafka.apache.org/44/configuration/producer-configs/#producerconfigs_partitioner.class)  
> [Apache Kafka ProducerRecord API](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/producer/ProducerRecord.html)  
> [Apache Kafka 分區擴充說明](https://kafka.apache.org/44/operations/basic-kafka-operations/#modifying-topics)  
> [Apache Kafka 處理語意說明](https://kafka.apache.org/44/design/design/#message-delivery-semantics)  
> [Apache Kafka 交易說明](https://kafka.apache.org/44/design/design/#using-transactions)  
> [Spring Kafka Retry Topic 運作方式](https://docs.spring.io/spring-kafka/reference/retrytopic/how-the-pattern-works.html)
