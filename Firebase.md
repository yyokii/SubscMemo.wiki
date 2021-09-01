# Firebase

## Firestore

* ID要素として、DocumentIDとServiceIDが存在しているがそれぞれ別物です。同じサービスの別プランを登録した際にそれは別項目として扱われる仕様なので、DocumentIDをServiceIDと同値にしていません。

### Firestoreのセキュリティルール

* ユーザー情報

|  パス名  | /user_profile/v1/users/{uid}                                 |
| :------: | ------------------------------------------------------------ |
|  `read`  | Authenticationにより付与された自身の`uid`の値と一致するドキュメントのみ許可 |
| `create` | Authenticationにより付与された自身の`uid`の値と一致するドキュメントのみ許可 |
| `update` | Authenticationにより付与された自身の`uid`の値と一致するドキュメントのみ許可 |
| `delete` | 許可しない。                                                 |

* ユーザーが保存しているサブスクリプションサービス

|  パス名  | /user_profile/v1/users/{uid}/subscribed_services/{id}     |
| :------: | --------------------------------------------------------- |
|  `read`  | Authenticationにより付与された自身の`uid`配下の場合は許可 |
| `create` | Authenticationにより付与された自身の`uid`配下の場合は許可 |
| `update` | Authenticationにより付与された自身の`uid`配下の場合は許可 |
| `delete` | Authenticationにより付与された自身の`uid`配下の場合は許可 |

* 既存のサブスクリプションサービス

|  パス名  | /subscription_services/v1/services/{id}    |
| :------: | ------------------------------------------ |
|  `read`  | Authenticationにより認証されている場合許可 |
| `create` | 許可しない                                 |
| `update` | 許可しない                                 |
| `delete` | 許可しない                                 |

* 既存のサブスクリプションサービスのプラン

|  パス名  | /subscription_services/v1/services/{id}/plans{planDocId} |
| :------: | --------------------------------------------- |
|  `read`  | Authenticationにより認証されている場合許可    |
| `create` | 許可しない                                    |
| `update` | 許可しない                                    |
| `delete` | 許可しない                                    |

* サブスクリプションサービスのカテゴリー

|  パス名  | /subscription_services/v1/categories/{id}  |
| :------: | ------------------------------------------ |
|  `read`  | Authenticationにより認証されている場合許可 |
| `create` | 許可しない                                 |
| `update` | 許可しない                                 |
| `delete` | 許可しない                                 |

* お知らせバナー

|  パス名  | /announcement/v1/banners/{id}  |
| :------: | ------------------------------------------ |
|  `read`  | Authenticationにより認証されている場合許可 |
| `create` | 許可しない                                 |
| `update` | 許可しない                                 |
| `delete` | 許可しない                                 |