When you follow this recipe, you will be able to story BTCUSDT ticks in `nots`.

Whenever you want to store a tick, simply call `storebitcoinprice`.

You can then list the bitcoin prices by calling `nots list bitcoin_ticks`.

```
 ID  TIME                        PRICE
 1   2021-07-17 20:16:54.498566  31356.918
 2   2021-07-17 20:17:07.310592  31353.211
 3   2021-07-17 20:17:08.502066  31353.192
 4   2021-07-17 20:17:10.301334  31352.794
 5   2021-07-17 20:17:11.373363  31352.794
 6   2021-07-16 20:18:57.274726  31352.794
 7   2021-07-15 20:19:03.657191  31352.794
 8   2021-07-16 20:21:21.019171  31320.328
 9   2021-07-16 20:21:22.195644  31320.331
 10  2021-07-16 20:21:23.309564  31320.334
 11  2021-07-16 20:21:24.585687  31320.341
```

If you want to list rates for a certain date, simply supply the `time__gte` and `time__lt` parameters. 

For example `nots list bitcoin_ticks --time__gte="2021-07-17" --time__lt="2021-07-18"` will produce the following output assuming your data looks like above:

```
 ID  TIME                        PRICE
 1   2021-07-17 20:16:54.498566  31356.918
 2   2021-07-17 20:17:07.310592  31353.211
 3   2021-07-17 20:17:08.502066  31353.192
 4   2021-07-17 20:17:10.301334  31352.794
 5   2021-07-17 20:17:11.373363  31352.794
```

## Setting up the resource

```
nots create resource --name=bitcoin_tick --plural=bitcoin_ticks
nots create field --resource=bitcoin_tick --name=time --type=datetime --default=now
nots create field --resource=bitcoin_tick --name=price --type=float
```

## The Application

```
#!/usr/bin/env bash

storebitcoinprice () {

    rate=$(curl -s "https://api.binance.com/api/v3/avgPrice?symbol=BTCUSDT" | jq -r ".price")
    nots create bitcoin_tick --price="$rate"

}
```