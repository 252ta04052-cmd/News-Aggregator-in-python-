def get_news():
    try:
        response = requests.get(RSS_URL, timeout=10)
        response.raise_for_status()

        root = ET.fromstring(response.content)

        print("\n" + "=" * 60)
        print("             📰 NEWS AGGREGATOR")
        print("=" * 60)

        items = root.findall(".//item")

        for i, item in enumerate(items[:10], start=1):
            title = item.findtext("title", "No title")
            link = item.findtext("link", "No link")
            description = item.findtext("description", "")

            print(f"\n{i}. {title}")
            print(f"   {description}")
            print(f"   🔗 {link}")
            print("-" * 60)

    except requests.RequestException:
        print("❌ Unable to fetch news. Check your internet connection.")

    except ET.ParseError:
        print("❌ Could not read the news feed.")


if __name__ == "__main__":
    get_news()
