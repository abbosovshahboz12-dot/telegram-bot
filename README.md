import os
import random
from aiogram import Bot, Dispatcher, types
from aiogram.types import Message
from aiogram.filters import Command
import asyncio

# Tokenni Render environment variables orqali olish
BOT_TOKEN = os.getenv("7335665339:AAGo2CdPIl1Gqgcnk6LIGmNTsHVktL6NR5o")

bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()

# Foydalanuvchilarning o‘yin ma’lumotlarini saqlash
games = {}

@dp.message(Command("start"))
async def start_game(message: Message):
    await message.answer("Assalomu alaykum! 🎮\nKeling, o‘yin o‘ynaymiz.\nMen 1 dan 10 gacha son o‘ylayman, siz toping!\n\n/startgame buyrug‘ini yuboring.")

@dp.message(Command("startgame"))
async def new_game(message: Message):
    number = random.randint(1, 10)
    games[message.from_user.id] = number
    await message.answer("Men 1 dan 10 gacha son o‘yladim. Topib ko‘ring! 🔢")

@dp.message()
async def guess_number(message: Message):
    if message.from_user.id not in games:
        await message.answer("❗ Avval /startgame buyrug‘ini yuboring.")
        return
    
    try:
        guess = int(message.text)
    except ValueError:
        await message.answer("Iltimos, faqat son kiriting 🔢")
        return

    number = games[message.from_user.id]

    if guess == number:
        await message.answer("🎉 To‘g‘ri topdingiz! Barakalla 👏")
        del games[message.from_user.id]
    elif guess < number:
        await message.answer("❌ Kichkina son. Yana urinib ko‘ring.")
    else:
        await message.answer("❌ Katta son. Yana urinib ko‘ring.")

async def main():
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
