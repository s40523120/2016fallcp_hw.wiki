Welcome to the 2016fallcp_hw wiki!

#W1.
創建github帳戶

創建倉儲add +(new repository)

倉儲1.2016fallcp_tw

fork→mdecourse/2016fallcp

#W2.

練習fork亂數分組程式的組員

新增branch分支 = (gh-pages)

下載ShareX 拍影片程式

ShareX → task setting.. → Screen Recorder → Screen Recording options → Download-設置Video source(電腦屏幕錄製GDI)

ShareX → Application settings.. → Paths → ShareX personal folder → 選擇影片儲存位子

#W3.

(clone 遠端文件到近端改版再推回遠端)

mkdir cpa

cd cpa (在哪個文件做事就cd至那文件)
1.git clone  ..克隆文件

2.git branch  ..檢查分支

4.git checkout  ..選擇分支 

5.git status  ..確認內容狀況(添加..刪除..之類的~)

6.git config --global user.name  ..使用者名稱

7.git config --global user.email  ..使用者E-mail 

8.git add -A  ..添加所有(all[-A])

9.git commit -m "XXXXX"  ..設定要推回的資料一個名稱 "-message"

10.git push origin  ..推回網頁(origin表示原網頁)

11.當版本上傳後 github pages 無法正確更新, 試著 git rm -f -r plugin/liquid_tags/test_data 後提交推送.
#w4.

((組員進行分組

並練習pull requests提出請求在別人的資料添加分組訊息  至mdecourse/2016fallcp分組資料

設置分組資料網至 第六組組長2016fallcp_ag6

並設置組員為協統者   並要求各組員fork-2016fallcp_ag6

#w5. 
2016Fall 程式練習題

https://mdecourse.github.io/2016fallcpa/blog/2016fall-cheng-shi-lian-xi-ti.html

秀出行號

點開view後將line number勾選

刪除執行區內的資料

選擇tool後點clear output

python更換執行區位置

選擇option後點vertical spilt

python的變數命名

只能由底線及字母開頭，不可使用數字開頭

python單行註解

在每一行開頭加上#

利用python找到分組名單檔案

印成員

data3 = open("w6_group.txt").read()

data3 = open("w6_list.txt").read()

print(data3)

group = data3.splitlines()

print(group)

計算數列行數


data3 = open("w6_group.txt").read()

data3 = open("w6_list.txt").read()

print(data3)

group = data3.splitlines()

print(len(group))

加上len就可以計算行數

印出第一行


data3 = open("w6_group.txt").read()

data3 = open("w6_list.txt").read()

print(data3)

group = data3.splitlines()

print(len(group))

print(group[0])

FOR迴圈


data3 = open("w6_group.txt").read()

data3 = open("w6_list.txt").read()

print(data3)

group = data3.splitlines()

print(len(group))

for i in group:

print(i)

#w6.

印出分組成員名單

全部程式為:

data3 = open("w6_group.txt").read()

data3 = open("w6_list.txt").read()

print(data3)

group = data3.splitlines()

print(len(group))

希望將分組資料轉為學員數列, 令為變數名稱 result_g

result_g = []

已經註冊者數列設為 registered

registered = open("w6_list.txt").read()

registered = registered.splitlines()


print(registered)

'''

for line in group:


去除每一行最後的空白成員

sline = line.split(",")


再將各組拆成個別組員後, 串成 result_g

for m in sline:

result_g.append(m)

container3 <= len(sline)

'''

每一個sline是一個數列，把sline拆成個別的

#w7.
把該做的都做好做滿不知道的自己找影片學習 https://vimeo.com/user24079973
#w8.
期中自評

https://pygroup-ag100.rhcloud.com/

#w9.