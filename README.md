# Ex08 Event Registration Web Application
## Date:11/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="SAVEETHA-ENGINEERING" >SAVEETHA&nbsp;&nbsp;ENGINEERING&nbsp;&nbsp;COLLEGE</div>
<div class="rectangle" ></div>
<div class="text-wrapper" >LOGIN</div>
<img class="screenshot" src="img/screenshot-2026-12-11-143616-1.png" />
<div class="div" >CULTURALS</div>
<img class="img" src="img/screenshot-2026-12-11-222655-1.png" /></div>
</body>
</html>
global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Irish Grover-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Irish Grover-Regular";
  src: local("Irish Grover-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Kelly Slab-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Kelly Slab-Regular";
  src: local("Kelly Slab-Regular");
}
style.css
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .SAVEETHA-ENGINEERING {
  position: absolute;
  top: 29px;
  left: 40px;
  width: 471px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #db1515;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle {
  position: absolute;
  top: 220px;
  left: 60px;
  width: 336px;
  height: 99px;
  background-color: #27c439;
  transform: rotate(0.71deg);
}

.android-medium .text-wrapper {
  position: absolute;
  top: 334px;
  left: 205px;
  width: 252px;
  font-family: "Irish Grover-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .screenshot {
  position: absolute;
  top: 29px;
  left: 429px;
  width: 240px;
  height: 241px;
  aspect-ratio: 1;
}

.android-medium .div {
  position: absolute;
  top: 435px;
  left: 149px;
  width: 362px;
  font-family: "Kelly Slab-Regular", Helvetica;
  font-weight: 400;
  color: #e9a12d;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .img {
  position: absolute;
  top: 584px;
  left: 103px;
  width: 424px;
  height: 233px;
  aspect-ratio: 1.82;
  object-fit: cover;
}
index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="CULTURAL-EVENTS" >CULTURAL&nbsp;&nbsp;EVENTS</div>
<div class="DANCE-SINGING-DRAMA" >*DANCE<br/>*SINGING<br/>*DRAMA<br/>*DEBATE<br/>*FASHION SHOW<br/>*MIME</div>
<img class="screenshot" src="img/screenshot-2026-12-11-222719-1.png" /></div>
</body>
</html>
global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
    -webkit-font-smoothing: antialiased;
    box-sizing: border-box;
}

html,
body {
    margin: 0px;
    min-height: 100%;
}

/* Blue color focus style */

button:focus-visible {
    outline: 2px solid #4a90e2 !important;
    outline: -webkit-focus-ring-color auto 5px !important;
}

a {
    text-decoration: none;
}

@font-face {
    font-family: "Irish Grover-Regular";
    src: local("Irish Grover-Regular");
}

@font-face {
    font-family: "Itim-Regular";
    src: local("Itim-Regular");
}
style.css
.android-medium {
    background-color: #ffffffff;
    width: 100%;
    min-width: 700px;
    min-height: 840px;
    position: relative;
}
.android-medium .CULTURAL-EVENTS {
    position: absolute;
    top: 59px;
    left: 52px;
    width: 472px;
    font-family: "Irish Grover-Regular", Helvetica;
    font-weight: 400;
    color: #000000;
    font-size: 40px;
    letter-spacing: 0;
    line-height: normal;
}
.android-medium .text {
    left: 81px;
    width: 537px;
    font-family: "Itim-Regular", Helvetica;
    font-weight: 400;
    color: #ff01c9f;
    font-size: 40px;
    letter-spacing: 0;
    line-height: normal;
}
.android-medium .screenshot {
    position: absolute;
    top: 464px;
    left: 39px;
    width: 545px;
    height: 357px;
    aspect-ratio: 1.53;
    object-fit: cover;
}
index.html
<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1"/>
    <meta charset="utf-8" />

    <link rel="stylesheet" href="globals.css">
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <div class="android-medium">
        <img class="sec-logo" src="img/sec-logo-1.png" />

        <div class="text-wrapper">THANK YOU</div>

        <div class="div">Let Your Talent Speak!</div>

        <img class="screenshot"
        src="img/screenshot-2026-12-11-224459-1.png" />

    </div>

</body>
</html>
global.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");

* {
    -webkit-font-smoothing: antialiased;
    box-sizing: border-box;
}

html,
body {
    margin: 0px;
    min-height: 100%;
}

/* a blue color as a generic focus style */

button:focus-visible {
    outline: 2px solid #4a90e2 !important;
    outline: -webkit-focus-ring-color auto 5px !important;
}

a {
    text-decoration: none;
}

@font-face {
    font-family: "Keania One-Regular";
    src: local("Keania One-Regular");
}

@font-face {
    font-family: "Knewave-Regular";
    src: local("Knewave-Regular");
}
style.css
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 630px;
  min-height: 755px;
  display: flex;
  flex-direction: column;
}

.android-medium .sec-logo {
  margin-left: 31px;
  width: 497px;
  height: 118px;
  margin-top: 38px;
  aspect-ratio: 4.21;
  object-fit: cover;
}

.android-medium .text-wrapper {
  margin-left: 99px;
  width: 304px;
  height: 50px;
  margin-top: 39px;
  font-family: "Keania One-Regular", Helvetica;
  font-weight: 400;
  color: #e71c1c;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .div {
  margin-left: 57px;
  width: 412px;
  height: 65px;
  margin-top: 36px;
  font-family: "Knewave-Regular", Helvetica;
  font-weight: 400;
  color: #6e17f1;
  font-size: 40px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .screenshot {
  margin-left: 68px;
  width: 494px;
  height: 336px;
  margin-top: 39px;
  aspect-ratio: 1.47;
  object-fit: cover;
}
```
## OUTPUT:
![image](https://github.com/lakshika180928/Figma/blob/main/Screenshot%202026-12-11%20225936.png)
![image](https://github.com/lakshika180928/Figma/blob/main/Screenshot%202026-12-11%20225947.png)
![image](https://github.com/lakshika180928/Figma/blob/main/Screenshot%202026-12-11%20230000.png)
## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
