# Ex08 Event Registration Web Application
## Date:18.12.2026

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
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="login-page" ><img class="sec-logo" src="img/sec-logo-01as-2048x412-1.png" />
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="text-wrapper" >Game Zone!!</div>
<div class="text-wrapper-2" >Login</div>
<div class="text-wrapper-3" >Register</div></div>
</body>
</html>

style.css

.login-page {
  background-color: var(--color-scheme-accents-green);
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.login-page .sec-logo {
  position: absolute;
  top: 49px;
  left: 16px;
  width: 655px;
  height: 132px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.login-page .rectangle {
  top: 218px;
  left: 186px;
  width: 359px;
  height: 442px;
  position: absolute;
  background-color: #d9d9d9;
}

.login-page .div {
  top: 514px;
  left: 350px;
  width: 1px;
  height: 11px;
  position: absolute;
  background-color: #d9d9d9;
}

.login-page .rectangle-2 {
  top: 468px;
  left: 619px;
  width: 3px;
  height: 1px;
  position: absolute;
  background-color: #d9d9d9;
}

.login-page .text-wrapper {
  position: absolute;
  top: 332px;
  left: 201px;
  width: 296px;
  font-family: "Jacques Francois Shadow-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
}

.login-page .text-wrapper-2 {
  position: absolute;
  top: 458px;
  left: 326px;
  width: 79px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: var(--color-scheme-grays-black);
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
}

.login-page .text-wrapper-3 {
  position: absolute;
  top: 527px;
  left: 312px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: var(--color-scheme-grays-black);
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

```
```
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="text-wrapper" >Game Zone’s Games:</div>
<div class="rectangle" ></div>
<img class="img" src="img/rectangle-7.svg" />
<div class="div" >MOBILE GAMING</div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-2" >FOOT BALL</div>
<div class="text-wrapper-3" >PUZZLE</div>
<div class="text-wrapper-4" >RACING</div>
<div class="text-wrapper-5" >VOLLEY BALL</div></div>
</body>
</html>

style.css
.android-medium {
  background-color: var(--color-scheme-accents-green);
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 76px;
  left: 54px;
  width: 467px;
  font-family: "Jacques Francois Shadow-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
}

.android-medium .rectangle {
  position: absolute;
  top: 206px;
  left: 253px;
  width: 301px;
  height: 61px;
  background-color: #d9d9d9;
}

.android-medium .img {
  position: absolute;
  top: 333px;
  left: 253px;
  width: 301px;
  height: 67px;
}

.android-medium .div {
  position: absolute;
  top: 355px;
  left: 305px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.android-medium .rectangle-2 {
  position: absolute;
  top: 450px;
  left: 253px;
  width: 301px;
  height: 73px;
  background-color: #d9d9d9;
}

.android-medium .rectangle-3 {
  position: absolute;
  top: 564px;
  left: 253px;
  width: 301px;
  height: 66px;
  background-color: #d9d9d9;
}

.android-medium .rectangle-4 {
  position: absolute;
  top: 678px;
  left: 254px;
  width: 300px;
  height: 69px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 225px;
  left: 332px;
  width: 200px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 476px;
  left: 331px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.android-medium .text-wrapper-4 {
  position: absolute;
  top: 586px;
  left: 337px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.android-medium .text-wrapper-5 {
  position: absolute;
  top: 706px;
  left: 313px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

```
```
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="text-wrapper" >Welcome Back!!</div>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="text-wrapper-2" >USERNAME:</div>
<div class="text-wrapper-3" >PASSWORD:</div>
<div class="text-wrapper-4" >ENTER YOUR EMAIL</div>
<div class="text-wrapper-5" >ENTER YOUR PASSWORD</div>
<div class="text-wrapper-6" >FORGOT PASSWORD</div>
<div class="rectangle-2" ></div>
<div class="text-wrapper-7" >LOGIN</div></div>
</body>
</html>

style.css

.android-medium {
  background-color: var(--color-scheme-accents-green);
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 106px;
  left: 62px;
  font-family: "Jacques Francois Shadow-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.android-medium .rectangle {
  top: 330px;
  left: 93px;
  width: 473px;
  height: 59px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .div {
  top: 472px;
  left: 93px;
  width: 464px;
  height: 65px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 284px;
  left: 107px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 444px;
  left: 106px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.android-medium .text-wrapper-4 {
  top: 357px;
  left: 116px;
  position: absolute;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.android-medium .text-wrapper-5 {
  top: 501px;
  left: 121px;
  position: absolute;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.android-medium .text-wrapper-6 {
  position: absolute;
  top: 562px;
  left: 378px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.android-medium .rectangle-2 {
  top: 741px;
  left: 238px;
  width: 165px;
  height: 52px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-7 {
  position: absolute;
  top: 757px;
  left: 277px;
  font-family: "Jersey 10-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 40px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}
```
```
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="text-wrapper" >THANK YOU</div>
<div class="rectangle" ></div>
<div class="div" >START PLAYING</div></div>
</body>
</html>

style.css
.android-medium {
  background-color: var(--color-scheme-accents-green);
  overflow: hidden;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 366px;
  left: 114px;
  width: 846px;
  font-family: "Jacques Francois Shadow-Regular", Helvetica;
  font-weight: 400;
  color: var(--color-scheme-grays-black);
  font-size: 64px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}

.android-medium .rectangle {
  position: absolute;
  top: 687px;
  left: 59px;
  width: 602px;
  height: 94px;
  background-color: #d9d9d9;
}

.android-medium .div {
  position: absolute;
  top: 723px;
  left: 120px;
  font-family: "Jaini-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 96px;
  letter-spacing: 0;
  line-height: 22px;
  white-space: nowrap;
}
```
## OUTPUT:
<img width="1917" height="1020" alt="Screenshot 2026-12-18 205146" src="https://github.com/user-attachments/assets/b1c6fb9d-b72e-47d4-85f5-6eb7813d0fd1" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
