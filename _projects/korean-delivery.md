---
layout: page
title: Korean food-delivery demand
description: Cleaning a year of public order data whose format kept changing
importance: 1
category: data
---

Public Korean food-delivery data comes as one CSV per region and month, with mixed encodings and columns that are renamed or disappear over time. I combined it into a single table of 992,535 rows and mapped where the format changed, so later analysis can tell a real drop in demand from a missing column.

In Busan in October 2022, 5 pm to 8 pm accounted for 41% of orders, and Mondays and Sundays were the busiest days.

**Tools:** Python, pandas. **Code:** [korean_delivery](https://github.com/donghyundannykim/korean_delivery)
