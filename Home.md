Welcome to the DIY-Power-BI-Project---Ecommerce-Orders- wiki!

The attached dataset contains E-Commerce orders of a company from multiple countries in 2023. It is a mobile accessories E-Commerce company with a global footprint. The company is headquartered in Bangalore in India. The supply chain of the company is very strong: customers are located in 14 countries and they receive orders within a week.

There are various ways in which a customer can order. An order can be placed using the company's app, its website, using WhatsApp and also via other sources (for example: dialing in the 24*7 support helpline number). Customers are divided into 5 categories: A, B, C, D, E.

The sales team in the company is structured into 5 teams: Alpha, Beta, Gamma, Delta and Epsilon. Every team has multiple Sales Managers and a few Sales POCs, typically 3-4. Every sales POC is given individual targets and the sum of the targets of the sales. POCs is the target of the Sales Manager.

Datasets:
Datasets

There are 3 tables within the Excel file: Orders, Customers and Sales Targets.

﻿﻿﻿Orders: it contains data corresponding to orders in 14 countries. The Order ID is unique for every order. One customer can place more than one order. The Order Datetime specifies the timestamp (GMT) when the order was placed. The Order Source specifies the source of the order: App, Website, Whatsapp or Other. Every order has a Sales POC associated with it. The Order Value is in rupees.

﻿﻿﻿Customers: The Customer ID is a unique ID for each customer. The age, gender, country and category which the customer is classified into is given in this table.

﻿﻿﻿Sales Targets: This table contains the Sales POC → Sales Manager mapping as well as the Sales Team of every Sales POC (Point of Contacty and hence Sales Manager. It also contains the targets that each Sales POC has been given.

**Note that Sales POCs are not limited to any customer or country. This means that a Sales POC can be responsible for orders placed by Customer A in Country X as well as for orders placed by Customer B in Country Y.**


