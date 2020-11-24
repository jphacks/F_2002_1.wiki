## 大雑把な流れ
1. apiサーバーにセンターデータ受信用のpostメソッドを立てる
1. IoTから上記のpostメソッドにデータを送る
1. センサー値からチャットを送信するかどうかの判定フラグのしきい値をmysqlに定義
1. postされたデータを加工
    1. 上記のしきい値を参照してチャット送信の判定フラグを追加
1. センターデータ用のreal time databaseを立てる
1. 加工されたデータをセンターデータ用のrtbにpush
1. センター用のfunctionを立てる
    1. チャット用のrtbのpushをトリガーにする
    1. チャット送信の判定フラグを見て、チャットのrtbへ植物のメッセージをpush

## IoTからのデータの送信形式
下記のデータはIoTデバイス（Raspberry Pi）からリクエストされる内容を表している  
マイコンと各種センサー+鉢から成る複数の栽培キットを束ねるラズパイがいて、それらをまとめたリクエストがサーバに飛んでくることを想定している
```json
{
  "raspi_device_id": 123456789, # ラズパイの個体識別ID
  "user_id": 123456789,
  "data": [
    {
      "psoc6_device_id": 123456789, # マイコンの個体識別ID
      "cultivation_id": 123456789, # 栽培中の植物のID
      "humidity": 67.2, # 湿度
      "temperature": 24.3, # 気温
      "illuminance": 500, # 照度
      "soil_moisture": 70.5, # 土壌湿度
      "pressure": 101300 # 気圧
    },
    {
      "psoc6_device_id": 123456789,
      "cultivation_id": 123456789,
      "humidity": 67.2,
      "temperature": 24.3,
      "illuminance": 500,
      "soil_moisture": 70.5,
      "pressure": 101300
    },
    ...
  ]
}
```

## IoTの認証
？？？

## mysqlに必要なテーブル・データ
？？？

## チャット送信フラグのロジック
？？？