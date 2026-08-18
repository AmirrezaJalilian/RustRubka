( روبیکا api درست حسابی نداره پس پیشنهاد میشه برید سمت یک برنامه دیگه ایرانی!، پیشنهاد: بله(یک برنامه با نام Bale) )

# RustRubka 

یه کتابخونه ساده و راحت برای کار با API ربات‌های روبیکا، نوشته شده با Rust. اگه می‌خوای ربات‌های روبیکا بسازی و مدیریت کنی، این کتابخونه دقیقاً همون چیزیه که نیاز داری. بی‌حاشیه، مستقیم و کاربردی!

## چیکار می‌کنه؟ 🤖

RustRubka بهت کمک می‌کنه تا با API روبیکا ارتباط برقرار کنی و ربات‌هایی بسازی که می‌تونن:
- پیام بفرستن و دریافت کنن
- کیبوردهای چت و اینلاین بسازن
- فایل، عکس، موسیقی و غیره آپلود کنن
- نظرسنجی بفرستن
- موقعیت مکانی و مخاطب‌ها رو مدیریت کنن
- و کلی چیز دیگه!

همه چیز به صورت async نوشته شده، پس سریع و کارآمد هست.

## نصبش چطوره؟ 📦

اول مطمئن شو که Rust رو نصب داری (اگر نه، برو به [rustup.rs](https://rustup.rs) و نصبش کن).

بعد، این کتابخونه رو به پروژه‌ت اضافه کن:

```toml
[dependencies]
rust_rubka = "0.1.0"
```

یا اگر می‌خوای از گیت‌هاب مستقیم بگیری:

```toml
[dependencies]
rust_rubka = { git = "https://github.com/AmirrezaJalilian/RustRubka" }
```

## چطور استفاده کنیم؟ 💻

اول، یه ربات در روبیکا بساز و توکنش رو بگیر. بعد، کد زیر رو ببین:

```rust
use rust_rubka::{Robot, Message};

#[tokio::main]
async fn main() {
    // ربات رو راه‌اندازی کن
    let mut robot = Robot::new(
        "توکن_ربات_تو".to_string(),
        None, // نام سشن (اختیاری)
        None, // auth (اختیاری)
        None, // key (اختیاری)
        None, // پلتفرم (اختیاری)
        None, // تایم‌اوت (اختیاری)
    );

    // هندلر برای پیام‌ها
    robot.on_message(None, Some(vec!["start".to_string()]), |bot, msg| {
        Box::pin(async move {
            msg.reply("سلام! من ربات هستم!").await.unwrap();
        })
    });

    // هندلر برای کال‌بک‌ها
    robot.on_callback(None, |bot, msg| {
        Box::pin(async move {
            println!("کال‌بک دریافت شد!");
        })
    });

    // ربات رو اجرا کن
    robot.run().await.unwrap();
}
```

این یه مثال ساده بود. حالا بیایید یه مثال کامل‌تر ببینیم.

## مثال‌های کاربردی 📝

### ارسال پیام با کیبورد اینلاین

```rust
use rust_rubka::{Robot, InlineBuilder};

#[tokio::main]
async fn main() {
    let mut robot = Robot::new("توکن".to_string(), None, None, None, None, None);

    robot.on_message(None, Some(vec!["menu".to_string()]), |bot, msg| {
        Box::pin(async move {
            let keypad = InlineBuilder::new()
                .row(&[
                    InlineBuilder::button_simple("btn1", "گزینه ۱"),
                    InlineBuilder::button_simple("btn2", "گزینه ۲"),
                ])
                .build();

            msg.reply_inline("منو رو انتخاب کن:", &keypad).await.unwrap();
        })
    });

    robot.on_callback(Some("btn1".to_string()), |bot, msg| {
        Box::pin(async move {
            msg.edit("گزینه ۱ انتخاب شد!").await.unwrap();
        })
    });

    robot.run().await.unwrap();
}
```

### ارسال فایل

```rust
robot.on_message(None, Some(vec!["file".to_string()]), |bot, msg| {
    Box::pin(async move {
        bot.send_document(
            &msg.chat_id,
            Some("path/to/file.pdf"),
            None,
            Some("یه فایل برای تست"),
            None,
            None,
            None,
            None,
            None,
            None,
        ).await.unwrap();
    })
});
```

### ارسال نظرسنجی

```rust
robot.on_message(None, Some(vec!["poll".to_string()]), |bot, msg| {
    Box::pin(async move {
        bot.send_poll(
            &msg.chat_id,
            "بهترین زبان برنامه‌نویسی چیه؟",
            &["Rust".to_string(), "Python".to_string(), "JavaScript".to_string()],
        ).await.unwrap();
    })
});
```

## API Reference 📚

### Robot

کلاس اصلی برای مدیریت ربات.

- `new(token, session_name, auth, key, platform, timeout)`: ربات رو می‌سازه.
- `on_message(filters, commands, handler)`: هندلر برای پیام‌ها.
- `on_callback(button_id, handler)`: هندلر برای کال‌بک‌ها.
- `on_inline_query(handler)`: هندلر برای کوئری‌های اینلاین.
- `send_message(chat_id, text, ...)`: پیام می‌فرسته.
- `send_poll(chat_id, question, options)`: نظرسنجی می‌فرسته.
- `send_location(chat_id, lat, lon, ...)`: موقعیت می‌فرسته.
- `send_contact(chat_id, first_name, last_name, phone)`: مخاطب می‌فرسته.
- `send_document(...)`, `send_image(...)`, etc.: فایل‌ها رو می‌فرسته.
- `run()`: ربات رو اجرا می‌کنه.

### Message

برای کار با پیام‌ها.

- `reply(text)`: پاسخ می‌ده.
- `edit(new_text)`: پیام رو ویرایش می‌کنه.
- `delete()`: پیام رو پاک می‌کنه.

### Builders

- `InlineBuilder`: برای کیبوردهای اینلاین.
- `ChatKeypadBuilder`: برای کیبوردهای چت.

برای جزئیات بیشتر، کد منبع رو چک کن یا داکیومنت کامل رو ببین.

## مشارکت 🤝

ایده داری یا باگی پیدا کردی؟ خوشحال می‌شیم کمک کنی! یه PR بفرست یا issue باز کن در [گیت‌هاب](https://github.com/AmirrezaJalilian/RustRubka).

