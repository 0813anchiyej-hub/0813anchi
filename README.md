# 0813anchi
import requests

def get_annual_rainfall(city="Nantou"):
    # 根據 API 需不需要中文城市做選擇
    api_url = f"http://api.weather.com.tw/annual_rainfall?city={requests.utils.quote(city)}"
    
    try:
        response = requests.get(api_url, timeout=10)
        response.raise_for_status()
        data = response.json()
        
        # 假設 API 回傳格式如下
        if data.get("status") == "success":
            annual_rainfall = data.get("rainfall")
            if annual_rainfall is not None:
                print(f"{city} 年雨量: {annual_rainfall} mm")
                return annual_rainfall
            else:
                print("API資料缺少rainfall")
        else:
            print(f"無法取得 {city} 的年雨量資料。")
    except requests.exceptions.RequestException as e:
        print(f"發生錯誤: {e}")

# 呼叫函式查詢南投（英文名稱）
get_annual_rainfall("Nantou")
# 如果API真要中文，則：
# get_annual_rainfall("南投")
