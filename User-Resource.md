All of the below documentation assumes that you have run the following in your python console first:

```python
import sendbird
sendbird.api_token = "Your Sendbird API Token here"
```

## [List users](https://docs.sendbird.com/platform/user#3_list_users)
```python
sendbird.User.list()
```

## [View a user](https://docs.sendbird.com/platform/user#3_view_a_user)
```python
user = sendbird.User.retrieve('professorragna')
```

## [Create a user](https://docs.sendbird.com/platform/user#3_create_a_user)
```python
sendbird.User.create(
  user_id='professorragna',
  nickname='Professor Ragna',
  profile_url='https://image.url' # URL of image that you'd like to upload
)
```

## [Update a user](https://docs.sendbird.com/platform/user#3_update_a_user)
```python
user = sendbird.User.retrieve('professorragna')
user.update(
  nickname='New Nickname',
  profile_url='New URL'
)
```

## [Delete a user](https://docs.sendbird.com/platform/user#3_delete_a_user)
```python
user = sendbird.User.retrieve('professorragna')
user.delete()
```

## [List user's group channels](https://docs.sendbird.com/platform/user#3_list_my_group_channels)

## [Leave all group channels](https://docs.sendbird.com/platform/user#3_leave_my_group_channels)

## [View user's number of unread messages](https://docs.sendbird.com/platform/user#3_view_number_of_unread_messages)

## [View user's number of unread items](https://docs.sendbird.com/platform/user#3_view_number_of_unread_items)

## [Mark all messages as read]()

## Block a user

## List user's blocked users

## Unblock a user

## Add a user's registration or device token

## List a user's registration or device tokens

## Remove a user's device token

## Remove all user's device tokens

## View who owns a registration or device token

## Remove a registration or device token from owner

## View a user's push preference

## Update a user's push preference

## Reset a user's push preference

## View a user's push preference for a channel

## Update a user's push preference for a channel

## List a user's muted channels

## List a user's bannned channels

## View a user's channel invite preference

## Update a user's channel invite preference

## Choose a user's push message template

## View a user's unread channel count

## View a user's group channel count by join status

## View a user's count preference of a channel

## Update a user's count preference of a channel

## Ban a user from channels with custom types

## Mute a user from channels with custom types

## Register a user as an operator of channels with custom types

## View a user's metadata

## Create metadata for user

## Update a user's metadata

## Delete a user's metadata