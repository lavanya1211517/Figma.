# Ex09 Event Registration Web Application
# Date:18-12-2026
# AIM:
To design, develop and deploy a web application for event registration.

# DESIGN STEPS:
## Step 1:
Create a new frame.

## Step 2:
Select any one preset size of your choice.

## Step 3:
Select the shapes you need.

## Step 4:
Import images as needed.

## Step 5:
Create pages based on your need and link them.

## Step 6:
Validate the HTML and CSS code.

## Step 6:
Publish the website in the given URL.

# DESIGN TOOL:
Figma

# CODE:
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
    /* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */
    
    @font-face {
      font-family: "Inter-ExtraBold";
      src: local("Inter-ExtraBold");
    }
    /* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
    
    @font-face {
      font-family: "Inter-Regular";
      src: local("Inter-Regular");
    }
    /* @FONTWARNING[{"type": "restricted", "family": "Inter-MediumItalic", "weight": "500", "style": "italic", "allowsCrossOrigin": false}] */
    
    @font-face {
      font-family: "Inter-MediumItalic";
      src: local("Inter-MediumItalic");
    }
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
    /* @FONTWARNING[{"type": "restricted", "family": "Iosevka Charon Mono-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
    
    @font-face {
      font-family: "Iosevka Charon Mono-Regular";
      src: local("Iosevka Charon Mono-Regular");
    }
    /* @FONTWARNING[{"type": "restricted", "family": "Inter-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */
    
    @font-face {
      font-family: "Inter-Regular";
      src: local("Inter-Regular");
    }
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
    <div class="desktop" ><p class="TRACK-EVENTS" ><span class="text-wrapper" >TRACK EVENTS</span>
    <span class="span" ></span></p>
    <div class="rectangle" ></div>
    <div class="div" >REGISTER</div>
    <div class="rectangle-2" ></div>
    <p class="dash-for-the-gold-in" >Dash for the gold<br/>in the fastest track<br/>event</p>
    <div class="text-wrapper-2" >100 METERS</div>
    <div class="rectangle-3" ></div>
    <div class="text-wrapper-3" >400 METERS</div>
    <p class="master-the-full-lap" >Master the full lap <br/>with speed and endurence</p>
    <img class="img" src="img/rectangle-4.svg" />
    <div class="text-wrapper-4" >1500 METERS</div>
    <p class="build-rhythm-and" >Build rhythm and<br/>push through the<br/>final stretch</p>
    <img class="rectangle-4" src="img/rectangle-5.svg" />
    <p class="BROWSE-UPCOMING" >BROWSE UPCOMING EVENTS,BOOK YOUR SPOT,<br/>AND NEVER MISS A MOMENT</p></div>
    </body>
    </html>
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
    <div class="desktop" ><div class="text-wrapper" >EVENT REGISTRATION FORM</div>
    <p class="ENTER-YOUR-NAME" ><span class="span" >ENTER</span>
    <span class="text-wrapper-2" >&nbsp;</span>
    <span class="span" >YOUR NAME:</span></p>
    <div class="div" >PHONE NO:</div>
    <div class="text-wrapper-3" >AGE:</div>
    <div class="text-wrapper-4" >ENTER YOUR EVENT:</div>
    <div class="rectangle" ></div>
    <div class="text-wrapper-5" >SUBMIT</div>
    <div class="text" ></div>
    <div class="rectangle-2" ></div>
    <div class="rectangle-3" ></div>
    <div class="rectangle-4" ></div>
    <div class="rectangle-5" ></div></div>
    </body>
    </html>
    .desktop {
      background-image: url(./img/desktop-1.png);
      background-size: cover;
      background-position: 50% 50%;
      width: 100%;
      min-width: 1440px;
      min-height: 1024px;
      position: relative;
    }
    
    .desktop .TRACK-EVENTS {
      position: absolute;
      top: 18px;
      left: calc(50.00% - 389px);
      width: 779px;
      font-family: "Inter-ExtraBold", Helvetica;
      font-weight: 800;
      color: transparent;
      font-size: 96px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .text-wrapper {
      color: #8a226f;
    }
    
    .desktop .span {
      color: #5d5fef;
    }
    
    .desktop .rectangle {
      position: absolute;
      top: 420px;
      left: 514px;
      width: 351px;
      height: 65px;
      background-color: var(--iris-60);
    }
    
    .desktop .div {
      position: absolute;
      top: 433px;
      left: 610px;
      width: 233px;
      font-family: "Inter-Regular", Helvetica;
      font-weight: 400;
      color: #000000;
      font-size: 32px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .rectangle-2 {
      position: absolute;
      top: 631px;
      left: 159px;
      width: 275px;
      height: 321px;
      background-color: #d9d9d9;
    }
    
    .desktop .dash-for-the-gold-in {
      position: absolute;
      top: 769px;
      left: 177px;
      width: 257px;
      font-family: "Inter-MediumItalic", Helvetica;
      font-weight: 500;
      font-style: italic;
      color: #000000;
      font-size: 24px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .text-wrapper-2 {
      position: absolute;
      top: 689px;
      left: 229px;
      font-family: "Inter-ExtraBold", Helvetica;
      font-weight: 800;
      color: var(--m3-schemes-on-error-container);
      font-size: 24px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .rectangle-3 {
      position: absolute;
      top: 632px;
      left: 628px;
      width: 282px;
      height: 320px;
      background-color: #d9d9d9;
    }
    
    .desktop .text-wrapper-3 {
      top: 675px;
      left: 659px;
      width: 226px;
      color: var(--m3syslight-medium-contrasterror);
      position: absolute;
      font-family: "Inter-ExtraBold", Helvetica;
      font-weight: 800;
      font-size: 24px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .master-the-full-lap {
      position: absolute;
      top: 773px;
      left: 667px;
      width: 218px;
      font-family: "Inter-MediumItalic", Helvetica;
      font-weight: 500;
      font-style: italic;
      color: #000000;
      font-size: 24px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .img {
      position: absolute;
      top: 631px;
      left: 1093px;
      width: 240px;
      height: 307px;
    }
    
    .desktop .text-wrapper-4 {
      top: 681px;
      left: 1110px;
      color: var(--color-text-warning-default);
      position: absolute;
      font-family: "Inter-ExtraBold", Helvetica;
      font-weight: 800;
      font-size: 24px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .build-rhythm-and {
      position: absolute;
      top: 771px;
      left: 1120px;
      font-family: "Inter-MediumItalic", Helvetica;
      font-weight: 500;
      font-style: italic;
      color: #000000;
      font-size: 24px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .rectangle-4 {
      position: absolute;
      top: 160px;
      left: 263px;
      width: 869px;
      height: 119px;
    }
    
    .desktop .BROWSE-UPCOMING {
      position: absolute;
      top: 179px;
      left: 349px;
      width: 754px;
      font-family: "Inter-Regular", Helvetica;
      font-weight: 400;
      color: var(--color-text-utilities-text-on-overlay);
      font-size: 32px;
      letter-spacing: 0;
      line-height: normal;
    }
    .desktop {
      background-color: #ffffff;
      width: 100%;
      min-width: 1440px;
      min-height: 1024px;
      position: relative;
    }
    
    .desktop .text-wrapper {
      position: absolute;
      top: 46px;
      left: 380px;
      width: 1006px;
      font-family: "Iosevka Charon Mono-Regular", Helvetica;
      font-weight: 400;
      color: #000000;
      font-size: 48px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .ENTER-YOUR-NAME {
      top: 273px;
      left: 52px;
      width: 342px;
      font-family: "Iosevka Charon Mono-Regular", Helvetica;
      position: absolute;
      font-weight: 400;
      color: #000000;
      font-size: 32px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .span {
      font-family: "Iosevka Charon Mono-Regular", Helvetica;
      font-weight: 400;
      color: #000000;
      font-size: 32px;
      letter-spacing: 0;
    }
    
    .desktop .text-wrapper-2 {
      font-size: 48px;
    }
    
    .desktop .div {
      position: absolute;
      top: 403px;
      left: 56px;
      width: 262px;
      font-family: "Iosevka Charon Mono-Regular", Helvetica;
      font-weight: 400;
      color: #000000;
      font-size: 32px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .text-wrapper-3 {
      position: absolute;
      top: 549px;
      left: 57px;
      width: 184px;
      font-family: "Iosevka Charon Mono-Regular", Helvetica;
      font-weight: 400;
      color: #000000;
      font-size: 32px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .text-wrapper-4 {
      top: 678px;
      left: 56px;
      width: 262px;
      font-family: "Inter-Regular", Helvetica;
      position: absolute;
      font-weight: 400;
      color: #000000;
      font-size: 32px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .rectangle {
      position: absolute;
      top: 923px;
      left: 461px;
      width: 349px;
      height: 49px;
      background-color: var(--color-icon-positive-secondary);
    }
    
    .desktop .text-wrapper-5 {
      position: absolute;
      top: 935px;
      left: 578px;
      width: 123px;
      font-family: "Inter-Regular", Helvetica;
      font-weight: 400;
      color: #000000;
      font-size: 32px;
      letter-spacing: 0;
      line-height: normal;
    }
    
    .desktop .text {
      position: absolute;
      top: 302px;
      left: 408px;
      width: 327px;
      font-family: "Iosevka Charon Mono-Regular", Helvetica;
      font-weight: 400;
      color: #000000;
      font-size: 32px;
      letter-spacing: 0;
      line-height: normal;
      white-space: nowrap;
    }
    
    .desktop .rectangle-2 {
      position: absolute;
      top: 272px;
      left: 360px;
      width: 375px;
      height: 85px;
      background-color: #d9d9d9;
    }
    
    .desktop .rectangle-3 {
      position: absolute;
      top: 403px;
      left: 276px;
      width: 399px;
      height: 65px;
      background-color: #d9d9d9;
    }
    
    .desktop .rectangle-4 {
      position: absolute;
      top: 540px;
      left: 157px;
      width: 109px;
      height: 78px;
      background-color: #d9d9d9;
    }
    
    .desktop .rectangle-5 {
      position: absolute;
      top: 662px;
      left: 330px;
      width: 405px;
      height: 99px;
      background-color: #d9d9d9;
    }
    :root {
      --m3syslight-medium-contrasterror: rgba(110, 47, 44, 1);
      --iris-60: rgba(165, 166, 246, 1);
      --m3-schemes-on-error-container: rgba(133, 34, 33, 1);
      --color-text-warning-default: var(--color-primitives-yellow-900);
      --color-text-utilities-text-on-overlay: var(--color-primitives-black-1000);
      --color-primitives-yellow-900: rgba(82, 37, 4, 1);
      --color-primitives-yellow-200: rgba(255, 241, 194, 1);
      --color-primitives-black-1000: rgba(12, 12, 13, 1);
      --color-primitives-white-1000: rgba(255, 255, 255, 1);
    }
    
    /*
    
    To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:
    
    <body data-m3-mode="light">
        <!-- the rest of your content -->
    </body>
    
    You can apply the theme on any DOM node, not just the `body`
    
    */
    
    [data-m3-mode="light"] {
      --m3-schemes-on-error-container: rgba(133, 34, 33, 1);
    }
    
    [data-m3-mode="light-high-contrast"] {
      --m3-schemes-on-error-container: rgba(255, 255, 255, 1);
    }
    
    [data-m3-mode="light-medium-contrast"] {
      --m3-schemes-on-error-container: rgba(255, 255, 255, 1);
    }
    
    [data-m3-mode="dark"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="dark-high-contrast"] {
      --m3-schemes-on-error-container: rgba(0, 0, 0, 1);
    }
    
    [data-m3-mode="dark-medium-contrast"] {
      --m3-schemes-on-error-container: rgba(0, 0, 0, 1);
    }
    
    [data-m3-mode="monochrome-LT"] {
      --m3-schemes-on-error-container: rgba(65, 14, 11, 1);
    }
    
    [data-m3-mode="monochrome-DT"] {
      --m3-schemes-on-error-container: rgba(242, 184, 181, 1);
    }
    
    [data-m3-mode="pink-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="pink-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="rose-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="rose-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="red-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="red-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="orange-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="orange-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="yellow-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="yellow-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="chartreuse-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="chartreuse-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="green-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="green-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="teal-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="teal-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="cyan-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="cyan-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="blue-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="blue-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="indigo-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="indigo-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-m3-mode="purple-LT"] {
      --m3-schemes-on-error-container: rgba(140, 29, 24, 1);
    }
    
    [data-m3-mode="purple-DT"] {
      --m3-schemes-on-error-container: rgba(249, 222, 220, 1);
    }
    
    [data-color-mode="SDS-light"] {
      --color-text-warning-default: var(--color-primitives-yellow-900);
      --color-text-utilities-text-on-overlay: var(--color-primitives-black-1000);
    }
    
    [data-color-mode="SDS-dark"] {
      --color-text-warning-default: var(--color-primitives-yellow-200);
      --color-text-utilities-text-on-overlay: var(--color-primitives-white-1000);
    }
    :root {
      --color-icon-positive-secondary: var(--color-primitives-green-600);
      --color-primitives-green-600: rgba(0, 153, 81, 1);
      --color-primitives-green-400: rgba(133, 224, 163, 1);
    }
    
    /*
    
    To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:
    
    <body data-color-mode="SDS-light">
        <!-- the rest of your content -->
    </body>
    
    You can apply the theme on any DOM node, not just the `body`
    
    */
    
    [data-color-mode="SDS-light"] {
      --color-icon-positive-secondary: var(--color-primitives-green-600);
    }
    
    [data-color-mode="SDS-dark"] {
      --color-icon-positive-secondary: var(--color-primitives-green-400);
    }



# OUTPUT:
<img width="1082" height="762" alt="Screenshot 2026-12-08 135326" src="https://github.com/user-attachments/assets/6b2eb661-f155-4bc9-8e8b-4a53a92bcb07" />
<img width="1077" height="766" alt="Screenshot 2026-12-08 135343" src="https://github.com/user-attachments/assets/18816875-7a88-480c-a737-1a8f26fa1b32" />


# RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
