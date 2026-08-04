#<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sale Banner</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    flex-direction: column;
    display: flex;
    background:#f5f5f5;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    font-family:Arial, sans-serif;
}

.banner{
    width:900px;
    height:450px;
    background:#fff;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:110px;
}

.left{
    width:50%;
    position:relative;
}

.off{
    color:#6b7c93;
    font-size:40px;
    font-weight:bold;
    margin-left:110px;
}

.circle{
    width:170px;
    height:170px;
    background:#f7c91e;
    border-radius:50%;
    position:absolute;
    top:20px;
    left:20px;
    padding: 10px;
}

.discount{
    position:relative;
    font-size:90px;
    font-weight:bold;
    color:#6b7c93;
    margin-left:60px;
    margin-top: 60px;
    z-index:1;
}

.top-text{
    color:#999;
    letter-spacing:3px;
    margin-left:70px;
    margin-bottom:10px;
}


.btn{
    margin-left:140px;
    margin-top:25px;
    background:#f7c91e;
    color:#000;
    border:none;
    padding:12px 30px;
    font-size:16px;
    cursor:pointer;
}

.right{
    width:40%;
    text-align:center;
}

.right img{
    width:280px;
}
</style>
</head>

<body>

<div class="banner">

    <div class="left">
        <div class="circle"></div>

        <p class="top-text">LAST CHANCE</p>

        <h3 class="discount">70%</h3>

        <h4 class="off">OFF ALL</h4>

        <button class="btn">START NOW</button>
    </div>

    <div class="right">
        <!-- Replace with your own image -->
        <img src="c:\Users\User\OneDrive\Pictures\OIP (8).png" alt="Shopping Cart">
    </div>

</div>

</body>
</html>
