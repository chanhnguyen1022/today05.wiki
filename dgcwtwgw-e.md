table MSTUSER.
PSN_CD		NUMERIC								
USERID          VARCHAR
PASSWORD        VARCHAR
USERNAME        VARCHAR
DELETE_YMD      TIMESTAMP
INSERT_YMD      VARCHAR
**
table MSTCUSTOMER.
CUSTOMER_ID      NUMERIC
CUSTOMER_NAME    VARCHAR
SEX              VARCHAR
BIRTHDAY         VARCHAR
EMAIL            VARCHAR
ADDRESS          VARCHAR
DELETE_YMD.      TIMESTAMP.

Phần login
Điều kiện login:
DELETE_YMD =null.

Phần search.
Delete customer thì nó lấy giờ hệ thống cập nhật vào delete_ymd của table MSTCUSTOMER.
Điều kiện search:
DELETE_YMD =null.
Sơn hotboy: éo hiểu mày muốn làm gì cả?
