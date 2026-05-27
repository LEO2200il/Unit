# Unit
Бот по советам в кс 2 
import asyncio
import random
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command
from aiogram.utils.keyboard import InlineKeyboardBuilder

# Токен (замени на новый, если перевыпустил!)
BOT_TOKEN = "8892160823:AAEVXfkI18JCFhAiYsqKiLodRTdDAqN4g"

bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()

# База советов по CS2
CS2_TIPS = [
    "🔥 **Совет по экономике:** Не закупайтесь в первом раунде на все деньги, если проиграли пистолетку. Сделайте эко или форс-бай по ситуации.",
    "💨 **Раскидка:** Выучите хотя бы 3 базовых смока на Mirage за атаку (Stan, Stairs, Jungle). Это поднимет ваш винрейт.",
    "🎯 **Стрельба:** В CS2 подергивание при спрее изменилось по сравнению с CS:GO. Тренируйте зажим на картах вроде Aim Botz.",
    "👟 **Позиционирование:** Всегда держите прицел на уровне головы предполагаемого противника, а не в пол. Избавляйтесь от привычки 'смотреть под ноги'.",
    "🔊 **Звук:** Информация — ключ к победе. Научитесь различать шаг по коврам от шага по металлическим поверхностям (например, на Nuke)."
]

# Ссылка на красивую картинку в стиле CS2 (можно заменить на свою)
CS2_AVATAR_URL = "https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=600&auto=format&fit=crop" # Заглушка игрового стиля

# Главное меню (Клавиатура)
def get_main_keyboard():
    builder = InlineKeyboardBuilder()
    builder.button(text="🎯 Получить совет по игре", callback_data="get_tip")
    builder.button(text="📊 Мой профиль (CS2 ID)", callback_data="my_profile")
    builder.button(text="💣 Проверить статус серверов", callback_data="server_status")
    builder.button(text="🏆 Актуальные турниры", callback_data="tournaments")
    builder.adjust(1) # Все кнопки в один ряд для удобства
    return builder.as_markup()

# Хэндлер на команду /start
@dp.message(Command("start"))
async def cmd_start(message: types.Message):
    welcome_text = (
        f"💣 **Добро пожаловать в штаб Counter-Strike 2, {message.from_user.first_name}!**\n\n"
        "Status: `CONNECTED TO SECURE SERVER` 🟢\n"
        "Ваша глобальная задача — победа в раунде. Я твой личный тактический помощник.\n\n"
        "Выбирай действие на панели управления ниже 👇"
    )
    
    # Отправляем "аватарку" стиля CS2 вместе с приветствием
    await message.answer_photo(
        photo=CS2_AVATAR_URL,
        caption=welcome_text,
        parse_mode="Markdown",
        reply_markup=get_main_keyboard()
    )

# Обработка нажатий на кнопки
@dp.callback_query()
async def process_callbacks(callback: types.CallbackQuery):
    if callback.data == "get_tip":
        tip = random.choice(CS2_TIPS)
        await callback.message.answer(tip, parse_mode="Markdown")
        
    elif callback.data == "my_profile":
        profile_text = (
            f"👤 **Профиль бойца:** {callback.from_user.first_name}\n"
            f"🆔 **Telegram ID:** `{callback.from_user.id}`\n"
            f"🏅 **Звание (симуляция):** Всемирная элита (The Global Elite)\n"
            f"📈 **Премьер рейтинг:** 21,500 PTS"
        )
        await callback.message.answer(profile_text, parse_mode="Markdown")
        
    elif callback.data == "server_status":
        await callback.message.answer("🖥 **Статус серверов Valve:**\n\n🟢 matchmaking: `NORMAL`\n🟢 webapi: `SURGING`\n🟢 inventory: `DELAYED`", parse_mode="Markdown")
        
    elif callback.data == "tournaments":
        await callback.message.answer("🏆 **Ближайшие мажоры и турниры:**\n\n1. PGL Major 2026 — В процессе ⚔️\n2. IEM Cologne — Регистрация открыта 🇩🇪", parse_mode="Markdown")
    
    # Обязательно уведомляем Telegram, что callback обработан (чтобы кнопка не «зависала»)
    await callback.answer()

# Запуск бота
async def main():
    print("Бот успешно запущен в режиме CS2!")
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
