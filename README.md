# Rein_Catalog
# Новый блок
!pip install nest_asyncio
# Новый блок
!pip install aiogram aiosqlite
# Новый блок
import asyncio
import logging
import aiosqlite
import nest_asyncio

from aiogram import Bot, Dispatcher, F
from aiogram.types import Message, CallbackQuery, ReplyKeyboardMarkup, KeyboardButton, InlineKeyboardMarkup, InlineKeyboardButton
from aiogram.filters import CommandStart, Command
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import State, StatesGroup
from aiogram.utils.keyboard import InlineKeyboardBuilder, ReplyKeyboardBuilder

# ================= 1. НАСТРОЙКИ =================
BOT_TOKEN = "8768044937:AAGqeqROGvbz5geeaH3U2j51LNUwvqmVBow"  # Твой новый токен от @BotFather
ADMIN_ID = 6355099489                  # ⚠️ Замени на свой реальный ID (узнай в боте @userinfobot)

logging.basicConfig(level=logging.INFO)

bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()

# ================= 2. БАЗА ДАННЫХ (SQLite) =================
DB_NAME = "catalog.db"

async def init_db():
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute("""
            CREATE TABLE IF NOT EXISTS products (
                id INTEGER PRIMARY KEY AUTOINCREMENT,
                name TEXT NOT NULL,
                description TEXT,
                price REAL NOT NULL
            )
        """)
        await db.commit()

async def get_all_products():
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT id, name, description, price FROM products") as cursor:
            return await cursor.fetchall()

async def get_product_by_id(product_id: int):
    async with aiosqlite.connect(DB_NAME) as db:
        async with db.execute("SELECT id, name, description, price FROM products WHERE id = ?", (product_id,)) as cursor:
            return await cursor.fetchone()

async def add_product_to_db(name: str, description: str, price: float):
    async with aiosqlite.connect(DB_NAME) as db:
        await db.execute(
            "INSERT INTO products (name, description, price) VALUES (?, ?, ?)",
            (name, description, price)
        )
        await db.commit()

# ================= 3. FSM (СОСТОЯНИЯ) =================
class AddProductFSM(StatesGroup):
    name = State()
    description = State()
    price = State()

# ================= 4. КЛАВИАТУРЫ =================
def main_keyboard(user_id: int):
    builder = ReplyKeyboardBuilder()
    builder.add(KeyboardButton(text="🛍 Каталог"))
    
    if user_id == ADMIN_ID:
        builder.add(KeyboardButton(text="⚙️ Админ-панель"))
        
    builder.adjust(2)
    return builder.as_markup(resize_keyboard=True)

# ================= 5. ХЕНДЛЕРЫ =================

@dp.message(CommandStart())
async def cmd_start(message: Message):
    await message.answer(
        f"Привет, {message.from_user.first_name}! Это бот-каталог.",
        reply_markup=main_keyboard(message.from_user.id)
    )

@dp.message(F.text == "🛍 Каталог")
async def show_catalog(message: Message):
    products = await get_all_products()
    
    if not products:
        await message.answer("В каталоге пока нет товаров 😔\nЗайдите в Админ-панель и добавьте первый товар!")
        return

    builder = InlineKeyboardBuilder()
    for prod in products:
        builder.add(InlineKeyboardButton(text=f"{prod[1]} ({prod[3]} руб.)", callback_data=f"prod_{prod[0]}"))
    
    builder.adjust(1)
    await message.answer("Выберите товар из списка:", reply_markup=builder.as_markup())

@dp.callback_query(F.data.startswith("prod_"))
async def show_product_detail(callback: CallbackQuery):
    product_id = int(callback.data.split("_")[1])
    product = await get_product_by_id(product_id)

    if product:
        p_id, name, desc, price = product
        text = f"📦 *{name}*\n\n📝 *Описание:* {desc}\n\n💰 *Цена:* {price} руб."
        
        builder = InlineKeyboardBuilder()
        builder.add(InlineKeyboardButton(text="🛒 Купить (демо)", callback_data=f"buy_{p_id}"))
        
        await callback.message.edit_text(text, reply_markup=builder.as_markup(), parse_mode="Markdown")
    else:
        await callback.answer("Товар не найден", show_alert=True)
    
    await callback.answer()

@dp.callback_query(F.data.startswith("buy_"))
async def process_buy(callback: CallbackQuery):
    product_id = callback.data.split("_")[1]
    await callback.answer(f"Заказ на товар #{product_id} оформлен!", show_alert=True)

# --- АДМИН-ПАНЕЛЬ И FSM ---

@dp.message(F.text == "⚙️ Админ-панель")
async def admin_panel(message: Message):
    if message.from_user.id != ADMIN_ID:
        await message.answer("У вас нет доступа к админ-панели.")
        return
    
    builder = InlineKeyboardBuilder()
    builder.add(InlineKeyboardButton(text="➕ Добавить товар", callback_data="admin_add_prod"))
    
    await message.answer("Панель администратора:", reply_markup=builder.as_markup())

@dp.callback_query(F.data == "admin_add_prod")
async def start_add_product(callback: CallbackQuery, state: FSMContext):
    if callback.from_user.id != ADMIN_ID:
        return
    
    await state.set_state(AddProductFSM.name)
    await callback.message.answer("Шаг 1/3: Введите название товара:")
    await callback.answer()

@dp.message(AddProductFSM.name)
async def process_name(message: Message, state: FSMContext):
    await state.update_data(name=message.text)
    await state.set_state(AddProductFSM.description)
    await message.answer("Шаг 2/3: Теперь введите описание товара:")

@dp.message(AddProductFSM.description)
async def process_description(message: Message, state: FSMContext):
    await state.update_data(description=message.text)
    await state.set_state(AddProductFSM.price)
    await message.answer("Шаг 3/3: Введите цену товара (например: 1500):")

@dp.message(AddProductFSM.price)
async def process_price(message: Message, state: FSMContext):
    try:
        price = float(message.text)
    except ValueError:
        await message.answer("⚠️ Ошибка! Введите цену числом (например, 500 или 1200.50):")
        return

    user_data = await state.get_data()
    
    await add_product_to_db(
        name=user_data['name'],
        description=user_data['description'],
        price=price
    )
    
    await message.answer(f"🎉 Товар *'{user_data['name']}'* на сумму {price} руб. успешно добавлен в базу!", parse_mode="Markdown")
    await state.clear()

# ================= 6. ЗАПУСК БОТА =================
async def main():
    await init_db()
    print("🚀 Бот успешно запущен!")
    await dp.start_polling(bot)

# Патч для работы asyncio в Google Colab
nest_asyncio.apply()

if __name__ == "__main__":
    asyncio.run(main())
