# Example process

For the purposes of this document we have selected an example based on the Painting Conservation Glossary from the Smithsonian Conservation Institute available [here](https://www.si.edu/mci/english/learn_more/taking_care/painting_glossary.html).

## Hosting

### Encoding Python script

The following Python script performs web scraping - extracting terms and descriptions from the list on the Smithsonian Painting Conservation Glossary webpage:

```python
import requests
from lxml import html

# replace tabs with spaces, normalize and trim whitespace
def clean(s):
   return " ".join(str(s).replace("\t", " ").strip().split())

# get the HTML page content from web URL
PAGE_URL = "https://www.si.edu/mci/english/learn_more/taking_care/painting_glossary.html"
LOCAL_FILE = "smithsonian.csv"
page = requests.get(PAGE_URL, timeout=5.000)
uri_base = "https://w3id.org/spg/concept/"

# success?
if page.status_code == 200:
   # parse out the specific list items we are interested in
   tree = html.fromstring(page.content)
   items = tree.xpath('//div[@id="site_sections"]/ul/li/p')

   with open(LOCAL_FILE, "w", encoding="utf-8") as output:
       line = f"\"concept id\",\"concept\",\"description\"\n"  # header
       output.write(line)
       i = 0
       for item in items:
           i = i + 1
           # parse and clean terms and descriptions
           concept = clean(item.xpath('./strong/text()')[0])
           desc = clean(item.xpath('./text()')[0][2:])  # removed first 2 chars (colon and space)
           desc = desc.replace('"','""') # escape quotation marks in the description
           line = f"\"{uri_base}{i}\",\"{concept}\",\"{desc}\"\n"  # item formatted as comma delimited term and description
           output.write(line)
else:
   print(f"Could not get data, status code {page.status_code} returned")
```

The script extracts the list of terms and descriptions and writes the results to a local CSV file which can be found here.
