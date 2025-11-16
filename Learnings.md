### Scraping the GTFS Schedule site 
* Instead of using BeautifulSoup to get the site's metadata, I could have just converted it into a JSON and that could have made it simpler to go through
* I still would have to analyse the HTML tags to get the transport types, so probably better to keep the old version. But outside of that, the JSON version would have worked.

HTML version:
'''
response = requests.get(GTFS_URL, headers=headers, timeout=30)
    soup = BeautifulSoup(response.text, features="html.parser")

    # 1. Extract version date
    date_filter = soup.find("th", string="Last Updated Date")
    date_format = "%d %B %Y"  # matches "19 September 2025"
    version_date = datetime.strptime(date_string, date_format)

    # 2. Extract download link
    download_filter = soup.find_all("a", attrs={"href": re.compile("gtfs.zip")})
    links = [a.get('href') for a in download_filter]

    if not links:
        raise ValueError("Could not find GTFS download link on the page")

    download_link = links[0] if links else ""
'''

JSON version:
```
import requests

url = "https://opendata.transport.vic.gov.au/api/3/action/package_show"
params = {"id": "gtfs-schedule"}

response = requests.get(url, params=params)
data = response.json()
date_format = "%Y-%m-%d"

# Get last modified date
version_date = data['result']['last_updated_date']
```