
# Code Documentation

---

The following code fetches data from the Flipkart website for mobile phones under 50000 and saves it in a CSV file.

### Import Required Libraries

``` python
import requests  
import pandas as pd
from bs4 import BeautifulSoup as bs
from urllib3.exceptions import InsecureRequestWarning
```

### Disable Insecure Request Warnings

``` python
requests.packages.urllib3.disable_warnings()
```

This code disables insecure request warnings.

### Initialize Lists

``` python
# Lists to store scraped data
Product_Name = []
Product_Price = []
Product_Rating = []
Product_Desc = []
Product_Reviews = []
```

These lists are used to store the product name, price, rating, description, and reviews.

### Fetch Data from Flipkart

``` python
# Scrape data from multiple pages (2 to 5)
for i in range(2,5):
    url = "https://www.flipkart.com/search?q=mobiles+under+50000&otracker=search&otracker1=search&marketplace=FLIPKART&as-show=on&as=off&page="+str(i)

    # Send request to the URL and get the response
    response = requests.get(url, verify=False)

    # Check if the response is successful (status code 200)
    if response.status_code == 200:
        ...
```

This code iterates through the pages of the search results on Flipkart for mobile phones under 50000. It sends a GET request to each page and fetches the HTML response.

### Parse HTML Response

``` python
        soup = bs(response.text, "lxml")

        # Find the link to the next page (NEXT Button link)
        link = soup.find("a", attrs={"class": "_1fQZEK"}).get("href") # type: ignore      # NEXT Button link
        product_list = "https://flipkart.com" + link # type: ignore
        box = soup.find("div", attrs={"class": "_1YokD2 _3Mn1Gg"})                # Whole page div
```

This code uses BeautifulSoup to parse the HTML response and extract the necessary data. It finds the link to the next page, constructs the URL for the product list, and finds the div containing all the products.

### Fetch Product Details

``` python
        # Fetch Name, Price, Rating, and Description of each mobile
        devices = box.find_all("div", attrs={'class' : "_4rR01T"})    # type: ignore
        for i in devices:
            # Scrape product name from website
            name = i.text 
            Product_Name.append(name)

        prices = box.find_all("div", attrs={'class' : "_30jeq3 _1_WHN1"}) # type: ignore
        for i in prices:
            # Scrape product price from website
            price = i.text.strip()
            Product_Price.append(price)

        rating = box.find_all("div", attrs={'class' : "_3LWZlK"}) # type: ignore
        for i in rating:
            # Scrape product rating from website
            rating = i.text.strip()
            Product_Rating.append(rating)

        details = box.find_all("ul", attrs={'class' : "_1xgFaf"})    # type: ignore
        for i in details:,
            # Scrape product details from website
            details = i.text.strip()
            Product_Desc.append(details)
```

These loops extract the product details from the parsed HTML. For each product, it finds the name, price, rating, and description.

### Create DataFrame and Save as CSV

``` python
df = pd.DataFrame({"Product Name": Product_Name, "Product Price": Product_Price, "Product Rating": Product_Rating, "Product Details": Product_Desc})
df.to_csv('Flipkart_Mobiles.csv', index=False)
```

This code creates a DataFrame using the extracted data and then saves it as a CSV file named "Flipkart_Mobiles.csv".

---

This code can be used to fetch mobile phone data from Flipkart and save it for further analysis or processing.
