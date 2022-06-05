# 直播 client/server
[使用套件](https://github.com/illuspas/Node-Media-Server/blob/master/README_CN.md)

## 前言
因為自己偶爾會在網路平台上進行直播，因此對於一場直播是如何被建立的感到興趣因此選擇這主題來進行研究。

## 直播架構原理 
圖片來源:https://ithelp.ithome.com.tw/articles/10208242
![image](https://user-images.githubusercontent.com/46275486/172035658-f9cb190f-af82-4021-bd98-d75298053d9a.png)

[安裝node.js跟設定npm](https://ithelp.ithome.com.tw/articles/10234060)

## 程式碼
```
<html>

<head>
    <title>Test</title>
</head>

<body>
    <script src="https://cdn.bootcss.com/flv.js/1.4.2/flv.min.js"></script>
    <video controls id="video"></video>

    <input type="text" />
    <button id="load">Load</button>
    <script>
        if (flvjs.isSupported()) {
            document.querySelector("#load").addEventListener("click", function () {
                const video = document.getElementById('video');
                const target = document.querySelector("input").value;
                const flvPlayer = flvjs.createPlayer({
                    type: 'flv',
                    url: `http://localhost:8000/live/${target}.flv`
                });
                flvPlayer.attachMediaElement(video)
                flvPlayer.load();
                flvPlayer.play();
            })
        }
    </script>
</body>

</html>
```
到了這裡差不多建立完成了，接下來要用直播端把rtmp串流到我們的server中
可以使用`ffmpeg`+`rtmp://localhost/live/mark`來將影音推到server
例如:
`ffmpeg -re -i mocha.mp4 -c copy -f flv rtmp://localhost/live/mark`

最後完成畫面:
![image](https://user-images.githubusercontent.com/46275486/172036115-a19a1fbd-13ff-459f-9228-0e8b6bbd3981.png)

## 參考教學
* https://ithelp.ithome.com.tw/articles/10208242
* https://ithelp.ithome.com.tw/articles/10234060