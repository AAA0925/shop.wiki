数据库表设计
首先，在 SQLite 数据库中创建一个用于存储卖家信息的表：

sql

CREATE TABLE IF NOT EXISTS Seller (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT NOT NULL,
    password TEXT NOT NULL
);
在初始化时插入一个默认账户：

sql

INSERT INTO Seller (username, password) VALUES ('admin', '123456');