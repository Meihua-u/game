<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>主播周年纪念册</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Microsoft Yahei", sans-serif;
        }
        body {
            overflow-x: hidden;
            background: #050512;
            min-height: 100vh;
            position: relative;
        }
        /* 星星（粉丝） */
        .star {
            position: absolute;
            width: 6px;
            height: 6px;
            background: #fff;
            border-radius: 50%;
            cursor: pointer;
            animation: twinkle 2s infinite alternate;
            transition: transform 0.2s;
        }
        .star:hover {
            transform: scale(2);
            background: #ffdd77;
        }
        @keyframes twinkle {
            0% {opacity:0.3;}
            100% {opacity:1;}
        }

        /* 弹窗：粉丝录音留言 */
        .modal {
            display: none;
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 100;
            background: rgba(20,20,40,0.95);
            padding:30px;
            border-radius:16px;
            border: 1px solid #6688ff;
            width: 400px;
            color:white;
        }
        .modal-close{
            position:absolute;
            top:10px;
            right:16px;
            font-size:24px;
            cursor:pointer;
        }
        .modal audio{
            width:100%;
            margin:16px 0;
        }
        .mask{
            display:none;
            position:fixed;
            inset:0;
            background:rgba(0,0,0,0.6);
            z-index:99;
        }

        /* 彩虹时间轴容器 */
        .timeline-wrap{
            position:absolute;
            top:50%;
            transform: translateY(-50%);
            width:100%;
            overflow-x:auto;
            overflow-y:hidden;
            padding:80px 0;
        }
        /* 彩虹轨道 */
        .rainbow-line{
            height:24px;
            background: linear-gradient(90deg,red,orange,yellow,green,cyan,blue,purple);
            position:relative;
            min-width:1600px;
            border-radius:12px;
        }
        /* 时间轴节点 */
        .time-node{
            position:absolute;
            top:-40px;
            transform: translateX(-50%);
            width:140px;
            text-align:center;
            color:white;
        }
        .time-node img{
            width:80px;
            height:80px;
            object-fit:cover;
            border-radius:10px;
            margin-bottom:6px;
            box-shadow:0 0 10px #ffffff70;
        }
        .time-node p{
            font-size:13px;
            line-height:1.4;
        }
    </style>
</head>
<body>
    <!-- 遮罩层 -->
    <div class="mask" id="mask"></div>
    <!-- 粉丝录音弹窗 -->
    <div class="modal" id="modal">
        <span class="modal-close" id="closeBtn">&times;</span>
        <h3 id="fanName">粉丝昵称</h3>
        <audio controls id="fanAudio">
            <source src="" type="audio/mpeg">
        
        <p id="fanMsg">粉丝想说的话</p>
    </div>

    <!-- 彩虹时间轴区域 -->
    <div class="timeline-wrap">
        <div class="rainbow-line">
            <!-- ===在这里增加时间节点===
                left: 百分比，控制节点在彩虹的位置
                替换img的src为截图链接，p写事件描述
            -->
            <div class="time-node" style="left:5%;">
                <img src="https://picsum.photos/id/237/80/80" alt="名场面">
                <p>开播第一天，和大家初次相遇</p>
            </div>
            <div class="time-node" style="left:30%;">
                <img src="https://picsum.photos/id/239/80/80" alt="名场面">
                <p>达成重要里程碑，直播间热闹非凡</p>
            </div>
            <div class="time-node" style="left:60%;">
                <img src="https://picsum.photos/id/240/80/80" alt="名场面">
                <p>难忘的联动直播，留下珍贵回忆</p>
            </div>
            <div class="time-node" style="left:90%;">
                <img src="https://picsum.photos/id/242/80/80" alt="名场面">
                <p>周年到来，我们一起走到这里</p>
            </div>
        </div>
    </div>

    <script>
        //粉丝数据，在这里添加粉丝：昵称、录音地址、留言、星星坐标
        const fanList = [
            {
                name:"小A",
                audio:"audio/fan1.mp3", //把录音文件放到audio文件夹
                msg:"很幸运遇见你，谢谢你一直陪伴我们",
                x:12,
                y:20
            },
            {
                name:"小B",
                audio:"audio/fan2.mp3",
                msg:"无数个夜晚，你的直播间治愈了我",
                x:75,
                y:70
            },
            {
                name:"小C",
                audio:"audio/fan3.mp3",
                msg:"新的一年祝你万事顺遂，直播越来越好",
                x:40,
                y:85
            }
        ];

        //渲染星星（粉丝）
        const body = document.body;
        fanList.forEach(fan=>{
            const star = document.createElement('div');
            star.className = "star";
            star.style.left = fan.x + "%";
            star.style.top = fan.y + "%";
            star.addEventListener('click',()=>{
                openModal(fan);
            })
            body.appendChild(star);
        })

        const modal = document.getElementById("modal");
        const mask = document.getElementById("mask");
        const closeBtn = document.getElementById("closeBtn");
        const fanNameDom = document.getElementById("fanName");
        const fanAudioDom = document.getElementById("fanAudio");
        const fanMsgDom = document.getElementById("fanMsg");

        function openModal(fan){
            fanNameDom.innerText = fan.name;
            fanAudioDom.src = fan.audio;
            fanMsgDom.innerText = fan.msg;
            modal.style.display = "block";
            mask.style.display = "block";
        }

        //关闭弹窗
        function closeModal(){
            modal.style.display = "none";
            mask.style.display = "none";
            fanAudioDom.pause();
        }
        closeBtn.onclick = closeModal;
        mask.onclick = closeModal;
    </script>
</body>
</html>
