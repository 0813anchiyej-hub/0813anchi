# 0813anchi
import requests

def get_cultural_events(month="2023-10"):
    # 政府資料開放平台正確 API URL (「資料表」的 resource id)
    api_url = "https://data.gov.tw/dataset/38365"

    params = {
        "limit": 100,  # 取得最多100筆，視資料情形調整
        # "filters" 的格式根據API而定，例如 {"活動月份":"2023-10"}
    }

    try:
        response = requests.get(api_url, params=params)
        response.raise_for_status()
        data = response.json()
        # 先檢查資料結構
        # print(data)  # 先看API回傳結構

        records = data.get("result", {}).get("records", [])
        # 根據欄位名稱 "活動月份" 來篩選
        month_events = [
            event for event in records if event.get('活動月份', '') == month
        ]
        if month_events:
            print(f"{month} 南投縣藝文活動資訊：")
            for event in month_events:
                title = event.get('活動名稱', '無標題')
                date = event.get('活動日期', '無日期')
                location = event.get('活動地點', '無地點')
                print(f"- {title} ({date}) - {location}")
        else:
            print(f"{month} 南投縣沒有藝文活動資訊。")
    except requests.exceptions.RequestException as e:
        print(f"發生錯誤: {e}")

get_cultural_events("2023-10")
