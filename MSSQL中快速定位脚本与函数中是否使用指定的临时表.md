
​```MSSQL
SELECT b.name 
       ,a.text,b.type
FROM  dbo.syscomments a left join dbo.sysobjects b    on  a.id=b.id  
WHERE  a.text like '%#Main_GoodsStocks_SaleBackBillInfo%' 
AND b.type IN ('p','fn')
​```