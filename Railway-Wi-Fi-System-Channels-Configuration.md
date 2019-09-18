我們以台北捷運為例，說明此演算法如何配置各 AP 的頻道。

淡水信義線（R 線）從 R02 至 R28 共有 27 個站，松山新店線（G 線）從 G01 至 G19 共有 19 個站，交會站為中正紀念堂站（R08、G10）與中山站（R11、G14）。假設每個站與站之間為等距，且沿線各裝設了 10 個 AP（包含該間距的起站），則總共有 442 個 AP，需要被配置相互不干擾的頻道。

下圖是台北捷運路網圖的一部分，主要呈現的是 R 線跟 G 線的兩個交會站：

![ Metro Taipei R x G ]( https://github.com/seliu/railway-wifi/blob/master/images/Metro%20Taipei%20G%20x%20R.png )

我們先從簡單的開始做起，假設 AP 的干擾範圍（半徑）與通訊範圍一致，將象山站（R02）至台北101/世貿站（R03）的干擾情況以 Graph 呈現，會如下所示：

![ Interference 200m - Line ]( https://github.com/seliu/railway-wifi/blob/master/images/Interference%20200m%20-%20Line.png )

（節點代表 AP，線段代表連結的兩個 AP 會干擾）

至於交會站的附近（以中正紀念堂站為例），還有來自其他線的干擾，以 Graph 呈現會如下圖所示：

![ Interference 200m - Cross ]( https://github.com/seliu/railway-wifi/blob/master/images/Interference%20200m%20-%20Cross.png )

（其中出現了 4 節點的 Complete Graph，也就是至少要 4 個頻道才能達成互不干擾）


接下來我們讓事情複雜一些，假設 AP 的干擾範圍（半徑）是通訊範圍的兩倍，將象山站（R02）至台北101/世貿站（R03）的干擾情況以 Graph 呈現，會如下所示：

![ Interference 400m - Line ]( https://github.com/seliu/railway-wifi/blob/master/images/Interference%20400m%20-%20Line.png )

至於交會站的附近（仍以中正紀念堂站為例），一樣有來自其他線的干擾，以 Graph 呈現會如下所示：

![ Interference 400m - Cross ]( https://github.com/seliu/railway-wifi/blob/master/images/Interference%20400m%20-%20Cross.png )

（其中出現了 6 節點的 Complete Graph，此時至少要 6 個頻道才能達成互不干擾）

經由數學的推導，若有 N 條線交會在同一站，而干擾半徑是通訊半徑的 K 倍，其干擾 Graph 需要的最少頻道數為 N∙(K+1)。而若新的技術可以讓同一站的所有 AP 都共用一個頻道，則最少所需頻道可以進一步減少為 N∙K+1。以上的關係可以寫成下面的式子：<BR>
N∙K+1 <= (# Channels Lower Bound) <= N∙(K+1) <BR>
* N:	 number of railway lines crossing the station <BR>
* K:	 interference radius / communication radius <BR>
* (N∙K+1): # channels required, when APs at the same station share the same channel <BR>
* N∙(K+1): # channels required, when APs at the same station on different lines use different channels <BR>


用演算法配置捷運紅線與綠線所有 AP 的頻道的結果如下圖所示，主要呈現交會站的部分，其他直線部分由於較單純（使用較少頻道）就不全列入：

![ Channels Config 400m - Cross ]( https://github.com/seliu/railway-wifi/blob/master/images/Channels%20Config%20400m%20-%20Cross.png )


程式的連結在此：
https://github.com/seliu/railway-wifi/blob/master/Railway%20Wi-Fi%20System%20Channels%20Configuration.ipynb


演算法簡單說明如下：
1. Clear current channels from candidate APs list <BR>
2. Prioritize candidate APs: high degree (interference) first, low available channels first <BR>
3. Assign channels according to the prioritized APs list <BR>
(a) Exclude current channels of neighbor (interference) APs from the AP’s available channels <BR>
(b) Assign the top one in available channels to the AP <BR>
(c) If no available channel left, then leave it empty. Configuration will report it out later. <BR>
4. Repeat Step-3 until the prioritized list exhausted <BR>


