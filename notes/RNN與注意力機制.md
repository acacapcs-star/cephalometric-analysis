---
title: RNN 與注意力機制

---

# RNN 與注意力機制

> 為特選整理的技術筆記。依線上課程第三講整理，加上自己查的補充與驗算。
> 系列：[機器學習基礎](https://hackmd.io/@acacapcsStar/r1Yerq2TGe)｜[深度神經網路]( https://hackmd.io/@acacapcsStar/rJ71WaCTMe)｜[姿態估計](https://hackmd.io/@acacapcsStar/HkeK2nATzx )

## 目錄
1. 為什麼需要 RNN
2. 五種輸入輸出結構
3. Vanilla RNN
4. 時間上的反向傳播（BPTT）
5. 梯度爆炸與消失
6. LSTM
7. 注意力機制（Attention）
8. Transformer
9. 速查表

---

## 1 為什麼需要 RNN

CNN 處理的是**固定大小**的輸入（一張影像、一個向量），輸出單一結果（分類、分割）。但很多資料是**序列**，長度不固定：一句話、一段影片、一串字。

**RNN（Recurrent Neural Network）** 就是為了處理序列：它有「記憶」，會把前一步的狀態帶到下一步。

> 🧠 **連到我做過的**：坦克的 PPO 每一步只看當下狀態；RNN 則把「過去」也一起帶進來，所以適合有前後關係的資料。

---

## 2 五種輸入輸出結構

| 結構 | 例子 | 輸入 → 輸出 |
| --- | --- | --- |
| one to one | 一般 CNN 分類 | 固定 → 固定 |
| **one to many** | 看圖說故事（Image Caption） | 一張圖 → 一串字（長度不定） |
| **many to one** | 情緒分類（Sentiment） | 一串字 → 一個標籤 |
| **many to many** | 機器翻譯 | 一串字 → 另一串字 |
| many to many（逐步） | 影片分類 | 每一幀都輸出一個結果 |

- Image Caption：影像 →（CNN / Vision Transformer）→ 特徵 →（RNN / LSTM）→ 語意生成
- **multi-layered RNN**：堆 2–4 層就好，不要太深

---

## 3 Vanilla RNN

每個時間點，用**同一組權重**更新隱藏狀態：

$$h_t = \tanh(W_{hh}\, h_{t-1} + W_{xh}\, x_t)$$

$$y_t = W_{hy}\, h_t$$

- h_t：這一步的記憶，由「上一步的記憶 h_{t-1}」和「這一步的輸入 x_t」決定
- **每個時間點共用同一個 W**（這是 RNN 的核心）

### 語言模型範例（逐字預測）
輸入 "h" → 預測下一個字 "e" → "l" → "l" → "o"：
- 每個字用 one-hot 當輸入（input layer）
- 經過 hidden layer 傳遞記憶
- output layer 給每個字一個分數，最高的就是預測

---

## 4 時間上的反向傳播（BPTT）

把 RNN 沿時間「攤開」，就變成一個很深的網路，再做反向傳播，叫 **BPTT（Backprop Through Time）**。

可以把 h_t 的式子合併成一個 W：

$$h_t = \tanh\left(\begin{bmatrix} W_{hh} & W_{xh}\end{bmatrix}\begin{bmatrix} h_{t-1} \\ x_t\end{bmatrix}\right) = \tanh\left(W\begin{bmatrix} h_{t-1} \\ x_t\end{bmatrix}\right)$$

**Truncated BPTT**：序列太長時，不一次攤開全部，切成一段一段算，省記憶體。

> 🧠 **連到深度神經網路筆記**：BPTT 就是第 6 節的反向傳播，只是沿「時間」展開。鏈鎖律一樣一路往回乘。

---

## 5 梯度爆炸與消失

從 h_t 往回傳到 h_0，會**一直乘上同一個 W（W_hh 的轉置）**，再加上重複的 tanh。問題就出在這個「一直乘」：

| W 最大奇異值 | 結果 | 解法 |
| --- | --- | --- |
| **> 1** | 梯度爆炸（Exploding） | **Gradient Clipping**：norm 太大就縮回來 |
| **< 1** | 梯度消失（Vanishing） | **改用 LSTM** |

> 🧠 **連到深度神經網路筆記**：這跟第 11 節「梯度消失」是同一個問題——層數（這裡是時間步）一多，梯度一路乘到趨近 0。差別是 RNN 乘的是同一個 W，所以更嚴重。

---

## 6 LSTM

**Long Short-Term Memory**：在 RNN 外面加一條「記憶細胞 c_t」，讓梯度有一條**不被打斷的路**可以往回流。

用四個閘控制這條記憶：

$$\begin{pmatrix} i \\ f \\ o \\ g \end{pmatrix} = \begin{pmatrix} \sigma \\ \sigma \\ \sigma \\ \tanh \end{pmatrix} W \begin{pmatrix} h_{t-1} \\ x_t \end{pmatrix}$$

$$c_t = f \odot c_{t-1} + i \odot g, \qquad h_t = o \odot \tanh(c_t)$$

| 閘 | 名稱 | 作用 |
| --- | --- | --- |
| **f** | forget gate | 要不要**清掉**舊的記憶 |
| **i** | input gate | 要不要**寫入**新東西 |
| **g** | gate gate | 要寫入**多少** |
| **o** | output gate | 要**透露多少**出來 |

- i、f、o 用 **sigmoid**（0~1，像開關）；g 用 **tanh**（−1~1，像內容）
- **不被打斷的梯度流**：c_t 那條線上只有 ⊙ 和 +，沒有一直乘 W，所以梯度不會消失

---

## 7 注意力機制（Attention）

翻譯時，輸出的每個字不該只看最後一個隱藏狀態，而該**回頭看輸入的每一個字，決定要注意誰**。

$$c_i = \sum_{j=1}^{T_x} a_{ij}\, h_j$$

- c_i：輸出第 i 個字時用的「上下文」，是所有輸入隱藏狀態 h_j 的**加權總和**
- a_ij：**注意力權重**，表示輸出 i 要多注意輸入 j

權重怎麼算（對齊分數經過 softmax）：

$$a_{ij} = \frac{\exp(e_{ij})}{\sum_{k=1}^{T_x} \exp(e_{ik})}, \qquad e_{ij} = a(s_{i-1}, h_j)$$

- e_ij 衡量「輸出 i 和輸入 j **對得有多齊**」
- softmax 讓權重加起來 = 1

> 🧠 這跟我在貝氏筆記學的 softmax 是同一個：把一堆分數變成和為 1 的機率。

---

## 8 Transformer

完全用注意力，不用 RNN。結構：

```
input embedding → position encoding → self-attention → encoder → ...
```

### 位置編碼（Position Encoding）
Transformer 沒有順序概念，所以要**手動加入位置資訊**：

$$PE(pos, 2i) = \sin\left(\frac{pos}{10000^{2i/d_{model}}}\right), \quad PE(pos, 2i+1) = \cos\left(\frac{pos}{10000^{2i/d_{model}}}\right)$$

把「位置向量」加到「字向量」上，模型才知道誰先誰後。

### 自注意力（Self-Attention）
每個字產生三個向量：**Query、Key、Value**（各由一個 linear 層得到）。

$$\text{Attention} = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$

步驟：
1. **MatMul**：Query × Key → 每對字的相關分數（例如「he」和「how」有多相關）
2. **Scale**：除以 √d_k，避免分數太大讓 softmax 太極端
3. **Softmax**：變成注意力權重
4. **× Value**：加權總和 = 輸出

> 範例：「As aliens entered our planet... the aliens」——self-attention 讓「the aliens」注意到前面的「aliens」，知道指的是同一個東西。

### 其他組件
- **Multi-headed attention**：同時做好幾組 Q/K/V，從不同角度看
- **Residual connection + Layer normalization**：接深層用（對應深度神經網路筆記的 ResNet）
- **Masked multi-head attention**：解碼時只能看已經生成的字，不能偷看未來
- **堆疊**：多層疊起來，進一步編碼資訊


**跟 CNN 的根本差異：沒有歸納偏差**

| | CNN | ViT |
|---|---|---|
| 局部性 | 寫死（3×3 kernel 只看鄰居） | **沒有**（每個 patch 從第一層就能看所有 patch） |
| 平移等變性 | 寫死（同一個 kernel 掃全圖） | **沒有**（要從資料學） |
| 參數共享 | kernel 在空間上共享 | attention 在位置間共享，但沒有空間結構 |
| 後果 | 小資料就能訓 | **要大量資料才能補上缺少的假設** |

一句話：**CNN 用架構省掉的東西，ViT 要用資料買。**

> 🧠 **連到拉密和坦克**：歸納偏差就是「事先做的假設」。CNN 假設鄰居重要、同一個圖案在哪裡都是同一個東西。這跟 RNN 假設「同一個規律在每個時間點成立」是同一種事——把假設寫死在架構裡，省下用資料去學的成本。

### 為什麼我選 CNN（HRNet）不選 ViT

不只是資料少，是**任務形狀不合**：

1. **資料量**：側顱 500–600 筆，ViT 勝過 ResNet 的分界在百萬張量級，差三個數量級
2. **位置精度**：ViT 把影像切成 16×16 的 patch，patch 內部的位置資訊被壓成一個向量後就丟了。我的誤差傳播說 1.5 px 在短臂角度上放大四倍——ViT 的最小刻度是一整個 patch，根本不夠細
3. **HRNet 全程維持高解析度**：一般 CNN 降解析度換語意再上採樣，位置已經丟了。HRNet 不降，正好保住我最在意的位置精度

> 預訓練補上了資料量，但自然影像跟 X 光分布差很遠、遷移打折。而且 patch 切分對次像素定位不利是架構問題，不會因為預訓練而改變。
### Vision Transformer（ViT）

把影像當成序列處理：

1. 把影像切成固定大小的小方塊（patch），例如 16×16
2. 每個 patch 展平成一個向量（就像一個「字」）
3. 加上位置編碼（不然不知道哪塊在哪裡）
4. 丟進上面的 Transformer encoder

> 🧠 **連到我的專案**：側顱資料只有 500–600 筆，遠少於 100 萬，所以**用 CNN（HRNet）比用 Vision Transformer 合理**。這也呼應胡教授說的「資料量決定模型規模」。

---

## 9 速查表

| 名詞 | 一句話 |
| --- | --- |
| RNN | 有記憶、處理序列，每步共用同一個 W |
| one/many 結構 | 看輸入輸出是單一還是序列 |
| BPTT | 沿時間攤開做反向傳播 |
| 梯度爆炸 | W 奇異值 > 1 → gradient clipping |
| 梯度消失 | W 奇異值 < 1 → 改用 LSTM |
| LSTM | 加記憶細胞 c_t，梯度不被打斷 |
| i/f/o/g | 寫入／遺忘／透露／內容 四個閘 |
| Attention | 輸出時回頭看輸入每個字、決定注意誰 |
| a_ij | 注意力權重，softmax 對齊分數 |
| Self-attention | softmax(QKᵀ/√dₖ)·V |
| Position encoding | 用 sin/cos 把位置加進字向量 |
| ViT vs ResNet | 資料少用 CNN，資料多用 ViT |
