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

## [Mark all messages as read](https://docs.sendbird.com/platform/user#3_mark_all_messages_as_read)

## [Block a user](https://docs.sendbird.com/platform/user#3_block_a_user)

## [List user's blocked users](https://docs.sendbird.com/platform/user#3_list_blocked_users)

## [Unblock a user](https://docs.sendbird.com/platform/user#3_unblock_a_user)

## [Add a user's registration or device token](https://docs.sendbird.com/platform/user#3_add_a_registration_or_device_token)

## [List a user's registration or device tokens](https://docs.sendbird.com/platform/user#3_list_registration_or_device_tokens)

## [Remove a user's device token](https://docs.sendbird.com/platform/user#3_remove_a_registration_or_device_token)

## [Remove all user's device tokens](https://docs.sendbird.com/platform/user#3_remove_a_registration_or_device_token)

## [View who owns a registration or device token](https://docs.sendbird.com/platform/user#3_view_who_owns_a_registration_or_device_token)

## [Remove a registration or device token from owner](https://docs.sendbird.com/platform/user#3_remove_a_registration_or_device_token_from_an_owner)

## [View a user's push preference](https://docs.sendbird.com/platform/user#3_view_push_preferences)

## [Update a user's push preference](https://docs.sendbird.com/platform/user#3_update_push_preferences)

## [Reset a user's push preference](https://docs.sendbird.com/platform/user#3_reset_push_preferences)

## [View a user's push preference for a channel](https://docs.sendbird.com/platform/user#3_view_push_preferences_for_a_channel)

## [Update a user's push preference for a channel](https://docs.sendbird.com/platform/user#3_update_push_preferences_for_a_channel)

## [List a user's muted channels](https://docs.sendbird.com/platform/user#3_list_muted_channels)

## [List a user's banned channels](https://docs.sendbird.com/platform/user#3_list_banned_channels)

## [View a user's channel invite preference](https://docs.sendbird.com/platform/user#3_view_channel_invitation_preference)

## [Update a user's channel invite preference](https://docs.sendbird.com/platform/user#3_update_channel_invitation_preference)

## [Choose a user's push message template](https://docs.sendbird.com/platform/user#3_update_channel_invitation_preference)

## [View a user's unread channel count](https://docs.sendbird.com/platform/user#3_view_number_of_channels_with_unread_messages)

## [View a user's group channel count by join status](https://docs.sendbird.com/platform/user#3_view_number_of_channels_by_join_status)

## [View a user's count preference of a channel](https://docs.sendbird.com/platform/user#3_view_count_preference_of_a_channel)

## [Update a user's count preference of a channel](https://docs.sendbird.com/platform/user#3_update_count_preference_of_a_channel)

## [Ban a user from channels with custom types](https://docs.sendbird.com/platform/user#3_ban_from_channels_with_custom_channel_types)

## [Mute a user from channels with custom types](https://docs.sendbird.com/platform/user#3_mute_in_channels_with_custom_channel_types)

## [Register a user as an operator of channels with custom types](https://docs.sendbird.com/platform/user#3_register_as_an_operator_to_channels_with_custom_channel_types)

## [View a user's metadata](https://docs.sendbird.com/platform/user_metadata#3_view_a_user_metadata)

## [Create metadata for user](https://docs.sendbird.com/platform/user_metadata#3_create_a_user_metadata)

## [Update a user's metadata](https://docs.sendbird.com/platform/user_metadata#3_update_a_user_metadata)

## [Delete a user's metadata](https://docs.sendbird.com/platform/user_metadata#3_delete_a_user_metadata)