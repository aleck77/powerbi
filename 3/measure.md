Color Theme
#3257A8
#EB8267

AVG Full Cycle Time (Days) = 
AVERAGEX(
    CALCULATETABLE(
        Orders,
        Orders[order_status] = "delivered",
        USERELATIONSHIP(Calendar[Date], Orders[order_delivered_customer_d])
    ),
    DATEDIFF(
        Orders[order_purchase_datestamp],
        Orders[order_delivered_customer_d],
        DAY
    )
)

### разрешение Дима 1280 * 658
Freight = SUM(order_items[freight_value])

### Sales
Active Customers = 
CALCULATE(
    DISTINCTCOUNT(customers[customer_id]),
    orders[order_status] = "delivered"
)

AVG Check = DIVIDE([Sales], DISTINCTCOUNT(orders[order_id]), 0)
Conversion = 
DIVIDE(
    [Sales_CNT],
    [Leads],
    0
)

Pipeline Value = 
CALCULATE(
    [Sales],
    orders[order_status] <> "delivered",
    orders[order_status] <> "canceled",
    orders[order_status] <> "unavailable")
Price = SUM(order_items[price])

Revenue = 
CALCULATE(
    [Sales], orders[order_status] = "delivered")
Sales = [Price]+[Freight]

Sales = [Price]+[Freight]

Sales_ = 
SUM(order_items[price]) + SUM(order_items[freight_value])

Sales_CNT = 
CALCULATE(
    DISTINCTCOUNT(orders[order_id]),
    orders[order_status] = "delivered"
)

### Calendar
calendar = 
ADDCOLUMNS (
    CALENDAR ( MIN ( 'orders'[order_purchase_timestamp] ), MAX ( 'orders'[order_delivered_customer_date] ) ),
    "Year", YEAR ( [Date] ),
    "Month_mmm", FORMAT ( [Date], "MMM", "en-GB" ),
    "Month Num", MONTH ( [Date] ),
    "Month sort", FORMAT ( [Date], "YYYYMM" ),
    "Month", FORMAT ( [Date], "MMMM", "en-GB" ),
    "Day", FORMAT ( [Date], "DD.MM.YYYY", "en-GB" ),
    "Week",
        FORMAT (
            MAX ( DATE ( YEAR ( [Date] ), 1, 1 ), [Date] - WEEKDAY ( [Date], 3 ) ),
            "DD.MMM",
            "en-GB"
        ) & "-"
            & FORMAT (
                MIN ( DATE ( YEAR ( [Date] ), 12, 31 ), [Date] + 7 - WEEKDAY ( [Date], 2 ) ),
                "DD.MMM",
                "en-GB"
            ),
    "Month Year", FORMAT ( [Date], "MMMM YYYY", "en-GB" ),
    "Day of Week", FORMAT ( [Date], "DDDD", "en-GB" ),
    "Week Num", WEEKNUM ( [Date], 2 ),
    "Week sort",
        IF (
            LEN ( WEEKNUM ( [Date], 2 ) ) = 1,
            FORMAT ( YEAR ( [Date] ), "" ) & "0" & FORMAT ( WEEKNUM ( [Date], 2 ), "" ),
            FORMAT ( YEAR ( [Date] ), "" ) & "" & FORMAT ( WEEKNUM ( [Date], 2 ), "" )
        ),
    "Day sort", FORMAT ( [Date], "YYYYMMDD" )
)

### Вычисляемый столбец для ProductCategory
Category = 
SWITCH(
    TRUE(),
    products[pr_sub_cat_name_en] IN {
        "Furni", "Housewares", "Bed Bath Table", "Furniture Decor","Home Comfort 2", "Home Confort","Home Appliances","Home Appliances 2","Home Construction"
    }, "Home & Living",
    
    products[pr_sub_cat_name_en] IN {
        "Computers Accessories", "Electronics", "Telephony", "Tablets Printing Image", "Console Game", "Computers", "Consoles Games"
    }, "Electronics",
    
    products[pr_sub_cat_name_en] IN {
        "Sports Leisure", "Toys", "Musical Instruments","Baby"
    }, "Sports & Leisure",
    
    products[pr_sub_cat_name_en] IN {
        "Health Beauty", "Perfumery"
    }, "Health & Beauty",
    
    products[pr_sub_cat_name_en] IN {
        "Fashion Bags Accessories", "Fashion Shoes", "Fashion Underwear Beach", "Fashio Male Clothing", "Fashion Sport", "Fashio Female Clothing","Fashion Male Clothing"
    }, "Fashion",
    
    products[pr_sub_cat_name_en] IN {
        "Books General Interest", "Stationery"
    }, "Books & Office",
    products[pr_sub_cat_name_en] IN {
        "Auto", "Stationery"
    }, "Auto",
    products[pr_sub_cat_name_en] IN {
        "Garden Tools", "Stationery"
    }, "Garden",
    
    "Favorites"
)

### Сравнениее
Revenue SPLY = 
CALCULATE(
    [Revenue],
    SAMEPERIODLASTYEAR(Calendar[Date])
)

Revenue YoY = [Revenue] - [Revenue SPLY]

Revenue YoY % = 
DIVIDE(
    [Revenue YoY],
    [Revenue SPLY],
    0
)

Revenue YoY % =
DIVIDE (
    [Revenue] - CALCULATE ( [Revenue], SAMEPERIODLASTYEAR ( Calendar[Date] ) ),
    CALCULATE ( [Revenue], SAMEPERIODLASTYEAR ( Calendar[Date] ) ),
    0
)

Revenu Prev Year = CALCULATE([Revenue], PREVIOUSYEAR('Calendar'[Date]))



On Time Item Rate = 
VAR DeliveredItems = 
    CALCULATE(
        COUNTROWS(Order_items),
        NOT ISBLANK(Orders[order_delivered_customer_date]),
        CROSSFILTER(Order_items[order_id], Orders[order_id], Both)
    )
VAR OnTimeItems = 
    CALCULATE(
        COUNTROWS(Order_items),
        NOT ISBLANK(Orders[order_delivered_customer_date]),
        Orders[order_delivered_customer_date] <= Orders[order_estimated_delivery_date],
        CROSSFILTER(Order_items[order_id], Orders[order_id], Both)
    )
RETURN
    DIVIDE(OnTimeItems, DeliveredItems, 0)

Avg Delivery Days (by Item) = 
AVERAGEX(
    CALCULATETABLE(
        Order_items,
        NOT ISBLANK(Orders[order_purchase_timestamp]),
        NOT ISBLANK(Orders[order_delivered_customer_date]),
        CROSSFILTER(Order_items[order_id], Orders[order_id], Both)
    ),
    DATEDIFF(
        Orders[order_purchase_timestamp],
        Orders[order_delivered_customer_date],
        DAY
    )
)

### Вычисляемый для весовой категории
Volume Category = 
VAR VolumeCM3 = Products[product_length_cm] * Products[product_height_cm] * Products[product_width_cm]
RETURN
SWITCH(
    TRUE(),
    ISBLANK(VolumeCM3), "1. Small (up to 5L)",
    VolumeCM3 <= 5000, "1. Small (up to 5L)",
    VolumeCM3 <= 15000, "2. Medium (5L - 15L)",
    VolumeCM3 <= 40000, "3. Large (15L - 40L)",
    "4. Extra Large (> 40L)"                        
)

Weight Category = 
VAR WeightG = Products[product_weight_g]
RETURN
SWITCH(
    TRUE(),
    ISBLANK(WeightG), "1. Light",
    WeightG <= 500, "1. Light",
    WeightG <= 2000, "2. Medium",
    WeightG <= 10000, "3. Heavy",
    "4. Extra Heavy"
)


Light up to 0.5kg
Medium 0.5 - 2kg
Heavy 2 - 10kg
Extra Heavy > 10kg