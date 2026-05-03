import logging
import sqlite3
from datetime import datetime, timedelta
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup, WebAppInfo
from telegram.ext import Application, CommandHandler, CallbackQueryHandler, ContextTypes
from telegram.constants import ParseMode

# ========== تنظیمات - این مقادیر رو خودت عوض کن ==========
TOKEN = "8490352036:AAFLeA0xkdAaCY6QpKY2K8caXIkZk6XsuGM"  # توکن رباتت
ADMIN_ID = 7715973828  # آیدی عددی خودت
# ⚠️ IMPORTANT: بعد از دیپلوی، این آدرس رو با آدرس Render خودت عوض کن
APP_URL = "https://YOUR-APP-NAME.onrender.com"  # بعداً این رو عوض کن

logging.basicConfig(level=logging.INFO)

# ========== دیتابیس ==========
def init_db():
    conn = sqlite3.connect('vpn_shop.db')
    c = conn.cursor()
    c.execute('''CREATE TABLE IF NOT EXISTS users (
        user_id INTEGER PRIMARY KEY,
        username TEXT,
        plan TEXT,
        expiry_date TEXT,
        is_active INTEGER DEFAULT 0,
        created_at TEXT
    )''')
    c.execute('''CREATE TABLE IF NOT EXISTS transactions (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        user_id INTEGER,
        plan_id TEXT,
        amount INTEGER,
        status TEXT DEFAULT 'pending',
        created_at TEXT
    )''')
    c.execute('''CREATE TABLE IF NOT EXISTS plans (
        id TEXT PRIMARY KEY,
        name TEXT,
        price INTEGER,
        days INTEGER
    )''')
    
    plans = [('1m', '1 ماهه', 49000, 30), ('3m', '3 ماهه', 119000, 90),
             ('6m', '6 ماهه', 199000, 180), ('12m', '12 ماهه', 349000, 365)]
    for p in plans:
        c.execute("INSERT OR IGNORE INTO plans VALUES (?, ?, ?, ?)", p)
    
    conn.commit()
    conn.close()
    print("✅ دیتابیس آماده شد")

# ========== دستور start ==========
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user
    conn = sqlite3.connect('vpn_shop.db')
    c = conn.cursor()
    c.execute("INSERT OR IGNORE INTO users (user_id, username, created_at) VALUES (?, ?, ?)",
              (user.id, user.username, datetime.now().isoformat()))
    conn.commit()
    conn.close()
    
    keyboard = [[InlineKeyboardButton("🛒 فروشگاه", web_app=WebAppInfo(url=f"{APP_URL}/app?user_id={user.id}"))],
                [InlineKeyboardButton("📊 وضعیت", callback_data="status")],
                [InlineKeyboardButton("👑 ادمین", callback_data="admin")]]
    
    await update.message.reply_text(
        "🌟 **فروشگاه VPN** 🌟\n\n✅ فروشگاه داخل تلگرام باز میشه\n✅ فعال‌سازی خودکار\n\n🔽 روی دکمه کلیک کن:",
        reply_markup=InlineKeyboardMarkup(keyboard),
        parse_mode=ParseMode.MARKDOWN
    )

async def status_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    user_id = query.from_user.id
    
    conn = sqlite3.connect('vpn_shop.db')
    c = conn.cursor()
    c.execute("SELECT plan, expiry_date, is_active FROM users WHERE user_id = ?", (user_id,))
    result = c.fetchone()
    conn.close()
    
    if not result or not result[2]:
        text = "❌ اشتراک فعالی نداری\nاز دکمه پایین خرید کن:"
        keyboard = [[InlineKeyboardButton("🛒 خرید", web_app=WebAppInfo(url=f"{APP_URL}/app?user_id={user_id}"))]]
        await query.edit_message_text(text, reply_markup=InlineKeyboardMarkup(keyboard))
        return
    
    expiry = datetime.fromisoformat(result[1])
    if expiry > datetime.now():
        days_left = (expiry - datetime.now()).days
        text = f"✅ **فعال**\n📦 {result[0]}\n⏳ {days_left} روز مونده"
    else:
        text = "⏰ منقضی شده"
    
    await query.edit_message_text(text)

async def admin_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    
    if query.from_user.id != ADMIN_ID:
        await query.edit_message_text("⛔ دسترسی غیرمجاز!")
        return
    
    keyboard = [[InlineKeyboardButton("📊 آمار", callback_data="admin_stats")],
                [InlineKeyboardButton("👥 لیست کاربران", callback_data="admin_list")],
                [InlineKeyboardButton("✅ فعال‌سازی کاربر", callback_data="admin_activate")]]
    await query.edit_message_text("⚙️ **پنل مدیریت**", reply_markup=InlineKeyboardMarkup(keyboard), parse_mode=ParseMode.MARKDOWN)

async def admin_stats(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    conn = sqlite3.connect('vpn_shop.db')
    c = conn.cursor()
    c.execute("SELECT COUNT(*) FROM users")
    total = c.fetchone()[0]
    c.execute("SELECT COUNT(*) FROM users WHERE is_active=1 AND expiry_date>?", (datetime.now().isoformat(),))
    active = c.fetchone()[0]
    conn.close()
    await query.edit_message_text(f"📊 **آمار**\n👥 کل: {total}\n✅ فعال: {active}", parse_mode=ParseMode.MARKDOWN)

async def admin_list(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    conn = sqlite3.connect('vpn_shop.db')
    c = conn.cursor()
    c.execute("SELECT user_id, username FROM users LIMIT 20")
    users = c.fetchall()
    conn.close()
    text = "📋 **لیست کاربران**\n\n" + "\n".join([f"🆔 {u[0]} | @{u[1] or '-'}" for u in users])
    await query.edit_message_text(text, parse_mode=ParseMode.MARKDOWN)

async def admin_activate(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    await query.edit_message_text("📝 دستور فعال‌سازی:\n`/activate [user_id] [plan_id]`\n\nمثال: `/activate 123456789 1m`", parse_mode=ParseMode.MARKDOWN)

async def activate_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id != ADMIN_ID:
        await update.message.reply_text("⛔ دسترسی غیرمجاز!")
        return
    
    try:
        args = context.args
        user_id = int(args[0])
        plan_id = args[1] if len(args) > 1 else '1m'
        
        conn = sqlite3.connect('vpn_shop.db')
        c = conn.cursor()
        c.execute("SELECT days FROM plans WHERE id=?", (plan_id,))
        days = c.fetchone()[0]
        expiry = (datetime.now() + timedelta(days=days)).isoformat()
        c.execute("UPDATE users SET plan=?, expiry_date=?, is_active=1 WHERE user_id=?", (plan_id, expiry, user_id))
        conn.commit()
        conn.close()
        
        await update.message.reply_text(f"✅ کاربر {user_id} با پلن {plan_id} فعال شد.")
        await context.bot.send_message(user_id, f"🎉 اشتراک {plan_id} فعال شد!\n📅 {expiry}")
    except:
        await update.message.reply_text("❌ خطا! فرمت: `/activate user_id plan_id`", parse_mode=ParseMode.MARKDOWN)

# ========== اصلی ==========
def main():
    init_db()
    app = Application.builder().token(TOKEN).build()
    
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("activate", activate_command))
    app.add_handler(CallbackQueryHandler(status_callback, pattern="status"))
    app.add_handler(CallbackQueryHandler(admin_callback, pattern="admin"))
    app.add_handler(CallbackQueryHandler(admin_stats, pattern="admin_stats"))
    app.add_handler(CallbackQueryHandler(admin_list, pattern="admin_list"))
    app.add_handler(CallbackQueryHandler(admin_activate, pattern="admin_activate"))
    
    print("🚀 ربات روشن شد!")
    app.run_polling()

if __name__ == "__main__":
    main()
