import json
from pathlib import Path

FILE = Path("games.json")


def load_data():
    if FILE.exists():
        try:
            data = json.loads(FILE.read_text(encoding="utf-8"))
            return data if isinstance(data, list) else []
        except (json.JSONDecodeError, OSError):
            print("خطا در خواندن اطلاعات.")
    return []


def save_data(data):
    FILE.write_text(
        json.dumps(data, ensure_ascii=False, indent=2),
        encoding="utf-8"
    )


def add_game(data):
    name = input("نام بازی: ").strip()
    genre = input("ژانر بازی: ").strip()

    if not name or not genre:
        print("نام و ژانر الزامی هستند.")
        return

    if any(game["name"].casefold() == name.casefold() for game in data):
        print("این بازی قبلاً ثبت شده است.")
        return

    try:
        hours = float(input("مدت بازی به ساعت: "))
        rating = float(input("امتیاز شخصی از 10: "))

        if hours < 0 or not 0 <= rating <= 10:
            print("مقادیر واردشده معتبر نیستند.")
            return
    except ValueError:
        print("لطفاً عدد معتبر وارد کنید.")
        return

    data.append({
        "name": name,
        "genre": genre,
        "hours": hours,
        "rating": rating,
        "completed": False
    })

    save_data(data)
    print("بازی ثبت شد.")


def complete_game(data):
    if not data:
        print("لیست بازی‌ها خالی است.")
        return

    for index, game in enumerate(data, 1):
        status = "تمام‌شده" if game["completed"] else "در حال بازی"
        print(f"{index}. {game['name']} - {status}")

    try:
        choice = int(input("شماره بازی: ")) - 1
        if not 0 <= choice < len(data):
            raise IndexError
    except (ValueError, IndexError):
        print("شماره نامعتبر است.")
        return

    data[choice]["completed"] = True
    save_data(data)
    print("وضعیت بازی به‌روزرسانی شد.")


def show_games(data):
    if not data:
        print("بازی‌ای ثبت نشده است.")
        return

    print("\n--- مجموعه بازی‌ها ---")

    for game in data:
        status = "تمام‌شده" if game["completed"] else "ناتمام"

        print(
            f"{game['name']} | {game['genre']} | "
            f"{game['hours']} ساعت | "
            f"امتیاز: {game['rating']}/10 | {status}"
        )


def show_report(data):
    if not data:
        print("اطلاعاتی برای گزارش وجود ندارد.")
        return

    total_hours = sum(game["hours"] for game in data)
    completed = sum(game["completed"] for game in data)
    average_rating = sum(game["rating"] for game in data) / len(data)

    favorite = max(data, key=lambda game: game["rating"])

    print("\n--- گزارش بازی‌ها ---")
    print(f"تعداد بازی‌ها: {len(data)}")
    print(f"بازی‌های تمام‌شده: {completed}")
    print(f"مجموع ساعات بازی: {total_hours:.1f}")
    print(f"میانگین امتیاز: {average_rating:.1f}")
    print(f"بالاترین امتیاز: {favorite['name']}")


def main():
    data = load_data()

    while True:
        print("\n1. افزودن بازی")
        print("2. ثبت اتمام بازی")
        print("3. مشاهده مجموعه")
        print("4. گزارش آماری")
        print("5. خروج")

        choice = input("انتخاب: ").strip()

        if choice == "1":
            add_game(data)
        elif choice == "2":
            complete_game(data)
        elif choice == "3":
            show_games(data)
        elif choice == "4":
            show_report(data)
        elif choice == "5":
            break
        else:
            print("گزینه نامعتبر است.")


if __name__ == "__main__":
    main()
