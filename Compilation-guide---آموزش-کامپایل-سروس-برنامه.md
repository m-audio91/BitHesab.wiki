##  آموزش کامپایل سورس بیت حساب برای برنامه نویسان
1. [این](https://github.com/m-audio91/CommonUtils) مخزن و مخزن  
[CommonUtils](https://github.com/m-audio91/CommonUtils)  
رو روی سیستم خودتون کلون کنید. (توجه: اگه موقع کلون کردن نام محل ذخیره کلون رو سیستمتون رو بصورت حروف کوچک وارد کنید یعنی به اینصورت  
`git clone https://github.com/m-audio91/CommonUtils commonutils`  
دیگه نیازی به انجام مرحله 3 نخواهید داشت و کلی کارتون راحت میشه. همگی مخازن من هم در همان سطح پوشه یکسان یعنی در کنار هم کلون کنید.)  
2. Free Pascal و Lazarus  
خودتون رو به آخرین نسخه ای که در صفحه [آخرین ارائه بیت حساب](https://github.com/m-audio91/BitHesab/releases)   آمده بروز کنید. اگر مشکلی برای رفتن نسخه دقیق دارید از برنامه عالی زیر کمک بگیرید  
[fpcupdeluxe](https://github.com/newpascal/fpcupdeluxe).  
3. پروژ برنامه را باز کنید  
bithesabgui.lpi یا bithesab.lpi  
برای نسخه های کنسولی و گرافیکی. برای هر حالت بیلد یا همون  
 Build mode  
به مسیر زیر رفته و آدرس مخزن  
CommonUtils  
را اضافه کنید:
`project > project options > compiler options > paths > Other unit files`  
مجددا توجه کنید که راه حل انجام ندادن این مرحله در توضیحات مرحله 1 گفته شد.  
4. کامپایل و اجرا کنید
5. مشکلی بود؟ در [اینجا](https://github.com/m-audio91/BitHesab/issues) گزارش کنید 

##  Compilation guide for programers
1. clone this repository plus [CommonUtils](https://github.com/m-audio91/CommonUtils) repository. (note: if you clone all of my repo's with lowercase name  
e.g. `git clone https://github.com/m-audio91/CommonUtils commonutils`  
then you won't have to do step 3 because the path names in my projects are already in lowercase and are relative path's, in fact I recommend you to do this)
2. update your Free Pascal and Lazarus to at least the version mentioned in [latest BitHesab release](https://github.com/m-audio91/BitHesab/releases) description. use [fpcupdeluxe](https://github.com/newpascal/fpcupdeluxe) if you have problem updating.
3. open the project (bithesabgui.lpi or bithesab.lpi) in Lazarus and go to `project > project options > compiler options > paths > Other unit files` to add *CommonUtils* folder to your unit search paths for every build target (see note on step 1 to see how to skip this step).
4. compile and run.
5. issues? please report [here](https://github.com/m-audio91/BitHesab/issues)