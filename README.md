# Task-Automation-with-Python-Scripts
This project demonstrates task automation using Python scripts. It automates small but repetitive real-life tasks such as moving files, extracting emails, or scraping web content. Automation saves time, reduces manual effort, and eliminates errors.
import os
import shutil
import re
import requests

def move_jpg_files():
    source = input("Enter source folder path: ").strip()
    destination = input("Enter destination folder path: ").strip()

    os.makedirs(destination, exist_ok=True)
    moved_files = 0

    for file in os.listdir(source):
        if file.lower().endswith(".jpg"):
            shutil.move(os.path.join(source, file), os.path.join(destination, file))
            moved_files += 1

    print(f"✅ {moved_files} .jpg files moved successfully!\n")


def extract_emails():
    input_file = input("Enter text file name (e.g., data.txt): ").strip()
    output_file = "emails.txt"

    try:
        with open(input_file, "r") as file:
            text = file.read()

        emails = re.findall(r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-z]{2,}", text)

        with open(output_file, "w") as file:
            for email in emails:
                file.write(email + "\n")

        print(f"✅ {len(emails)} emails extracted and saved to {output_file}\n")

    except FileNotFoundError:
        print("❌ Input file not found. Please check the file name.\n")


def scrape_webpage_title():
    url = input("Enter webpage URL (e.g., https://example.com): ").strip()
    output_file = "title.txt"

    try:
        response = requests.get(url, timeout=10)

        # Extract title using regex
        title = re.search(r"<title>(.*?)</title>", response.text, re.IGNORECASE)

        if title:
            with open(output_file, "w", encoding="utf-8") as file:
                file.write(title.group(1))
            print(f"✅ Webpage title saved to {output_file}\n")
        else:
            print("❌ Could not extract title.\n")

    except requests.exceptions.RequestException as e:
        print(f"❌ Error fetching webpage: {e}\n")


def main():
    while True:
        print("⚡ Task Automation Menu")
        print("1. Move all .jpg files from one folder to another")
        print("2. Extract all email addresses from a .txt file")
        print("3. Scrape the title of a webpage and save it")
        print("4. Exit")

        choice = input("\nEnter your choice (1-4): ").strip()

        if choice == "1":
            move_jpg_files()
        elif choice == "2":
            extract_emails()
        elif choice == "3":
            scrape_webpage_title()
        elif choice == "4":
            print("👋 Exiting... Goodbye!")
            break
        else:
            print("❌ Invalid choice. Please try again.\n")


if __name__ == "__main__":
    main()
