### Scraping the GTFS Schedule site
* Instead of using BeautifulSoup to parse the site with HTML, I could have just converted it into a JSON and that could have made it simpler to go through
```
import requests

url = "https://opendata.transport.vic.gov.au/api/3/action/package_show"
params = {"id": "gtfs-schedule"}

response = requests.get(url, params=params)
data = response.json()
date_format = "%Y-%m-%d"

# Get last modified date
result = data['result']
last_updated = data['result']['last_updated_date']
print(f"Last modified: {last_updated}")
```