

Learn Java [Date wiki](https://github.com/Yash-777/LearnJava/wiki/Date), [OS Date samples](https://github.com/Yash-777/LearnJava/tree/master/src/com/github/os)


---

<details>
  <summary>DATE: From List of Products, Find the most recent Sale product item info</summary>

------


```java
public class DatesTest {
    static String[] datePatterns = {
            "yyyy-MM-dd'T'HH:mm:ss.SSS'Z'", "yyyy-MM-dd'T'HH:mm:ss"
    };
    public static void main(String[] args) throws ParseException {
        String dateStr = "2019-07-25T18:00:00.000Z";
        parseDate(dateStr, datePatterns[0]);
        
        List<Product> productList = Arrays.asList(
            getProduct(1, 100, "Product 1", "2019-07-25T18:00:00.000Z", "2019-01-01T00:00:00.000Z"),
            getProduct(2, 200, "Product 2", "2021-05-10T10:00:00.000Z", "2022-03-15T00:00:00.000Z"),
            getProduct(3, 150, "Product 3", "2022-09-05T08:00:00.000Z", "2021-11-30T00:00:00.000Z"),
            getProduct(4, 300, "Product 4", "2022-09-05T07:00:00.000Z", "2022-03-16T00:00:00.000Z")
                );
        // Find the most recent sale date
        String mostRecentSaleDate = productList.stream()
                .map(Product::getSaleDate)
                .max(Comparator.naturalOrder()).orElse(null);
        System.out.println("Most Recent Sale Date: " + mostRecentSaleDate);
        // Find the most recent manufactured date
        Date mostRecentManufacturedDate = productList.stream()
                .map(Product::getManufacturedDate)
                .max(Comparator.naturalOrder()).orElse(null);
        System.out.println("Most Recent Manufactured Date: " + mostRecentManufacturedDate);
        
        // Find the most recent Sale product item info
        Product mostRecentSaledProduct = productList.stream()
                .max(Comparator.comparing(p -> parseDate(p.getSaleDate(), datePatterns[0]) )).orElse(null);
        System.out.println("Most Recent Sale: " + mostRecentSaledProduct);
        // Find the most recent manufactured product item info
        Product mostRecentManufacturedProduct = productList.stream()
                .max(Comparator.comparing(Product::getManufacturedDate)).orElse(null);
        System.out.println("Most Recent Manufactured: " + mostRecentManufacturedProduct);
        
    }
    public static Product getProduct(int id, int price, String name, String saleDate, String mnfDate) {
        return Product.builder().id(id).price(price)
                .name(name).saleDate(saleDate)
                .manufacturedDate( parseDate(mnfDate, datePatterns[0]) )
                .build();
    }
    public static Date parseDate(String dateStr, String datePattern) {
        try {
            // Create a SimpleDateFormat object with the desired date format
            DateFormat dateFormat = new SimpleDateFormat( datePattern );
            // Parse the string date to obtain a Date object
            Date date = dateFormat.parse(dateStr);
            return date;
        } catch (ParseException e) {
            e.printStackTrace();
            return null;
        }
    }
}
@Data @Builder
class Product {
    int id, price;
    String name, saleDate;
    java.util.Date manufacturedDate;
}
```

-----

</details>