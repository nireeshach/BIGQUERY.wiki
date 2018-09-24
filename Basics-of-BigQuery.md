https://cloud.google.com/bigquery/docs/bigquery-classic-ui

http://pandas.pydata.org/pandas-docs/stable/indexing.html#indexing-view-versus-copy(to connect biquery and python , pandas)

import pandas as pd
from pandas.io import gbq

query = "SELECT item_num, order_num,qty_shipped,selling_price FROM `sandbox-211511.LIDD_Dataset.Transactions` LIMIT 100"

df = gbq.read_gbq(
    query,
    project_id="sandbox-211511",
    private_key="/home/sds-04/nireesha/Bigquery_LIDD/sandbox-211511-b48afd6f7b25.json",
    dialect="standard",
)
