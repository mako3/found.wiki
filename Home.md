# found 

Simple viewer of archived chat log specialized for Google Chat. 

foundは、Google Chatからエクスポートしたメッセージログの簡易的なビュアーです。

## Background

I was using Google Chat. However, I had to stop using Google Chat to use other chat system. 
Though Google Chat support export feature (Google Takeout), those files are difficult to search old conversation logs. 
The project "found" is to solve the situation. This is the system to import conversation logs and provide search feature. 

私はかつてGoogle Chatを利用しておりましたが、他のチャットシステムに移行する必要に迫られました。
Google Chatはメッセージのエクスポート機能(Google Takeout)を備えているものの、このファイルを利用して過去のやりとりを検索することは困難です。
"found"はこの問題を解決するためのプロジェクト(ツール)です。このツールは、過去のメッセージログを読み込み検索可能とするためのシステムです。

## Support Language / Timezone

* Almost all UI is specialized for Japanese user 日本語話者向けです。
* Timezone is specialized for Asia/Tokyo (GMT+09:00) 表示するタイムゾーンは日本に固定しています。

## Features 

1. Message Search
2. Json Importer
3. User Management

### Message Search

 | ![found-message-search](https://github.com/user-attachments/assets/1d03e637-d992-4878-ada6-452a2a0ecd9a) |
 | ----- |

User can search messages by:
* message text (full-text search)
* message url
* created date
* creator email
* scope

User can search/access messages in the scope:
* private space which he/she belonged to
* public (discovarable) spaces

### Json Importer

| ![found-admin1](https://github.com/user-attachments/assets/446804fa-bd72-436a-a897-40de7d04bdea) |
| ----- | 

| ![found_admin2](https://github.com/user-attachments/assets/e4084bd4-8f1c-4ade-8243-cbe0fc702546) |
| ----- | 

User (who has 'ADMIN' role) can upload json files (messages.json, group_info.json) which can be exported with Google Takeout.

###  User Management

| ![found-login1](https://github.com/user-attachments/assets/079b0ee5-31f4-482d-bacd-849736d9a46f) |
| ----- | 

| ![found-login2](https://github.com/user-attachments/assets/382a4899-f488-4368-b66f-635ca57aa246) |
| ----- | 

User need his/her own user account to login. User (who has 'ADMIN' role) can register new user account. 