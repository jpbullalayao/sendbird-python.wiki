All of the below documentation assumes that you have run the following in your python console first:

```python
import sendbird
sendbird.api_token = "Your Sendbird API Token here"
```

## [List open channels](https://docs.sendbird.com/platform/open_channel#3_list_channels)
```python
sendbird.OpenChannel.list()
```

## [View an open channel](https://docs.sendbird.com/platform/open_channel#3_view_a_channel)
```python
channel = sendbird.OpenChannel.retrieve('channel_url_here')
```

## [Create an open channel](https://docs.sendbird.com/platform/open_channel#3_create_a_channel)
```python
channel = sendbird.OpenChannel.create(
  name='Channel Name here',
  channel_url='Channel URL here',
  cover_url='https://image.url' # URL of image to be uploaded here
)
```


## [Update an open channel](https://docs.sendbird.com/platform/open_channel#3_update_a_channel)
```python
channel = sendbird.OpenChannel.retrieve('channel1')
channel.update(
  name='New Channel Name here',
  channel_url='New Channel URL here',
  cover_url='https://image.url' # URL of image to be uploaded here
)
```

## [Delete an open channel](https://docs.sendbird.com/platform/open_channel#3_delete_a_channel)
```python
channel = sendbird.OpenChannel.retrieve('channel1')
channel.delete()
```

## [List participants](https://docs.sendbird.com/platform/open_channel#3_list_participants)
```python
channel = sendbird.OpenChannel.retrieve('channel1')
channel.list_participants()
```

## Freeze an open channel

## List banned users

## View a ban on a user

## Ban a user

## Update a ban on a user

## Unban a user

## List muted users in channel

## View a mute on a user

## Mute a user

## Unmute a user

## List messages in an open channel

## Send a text message in an open channel

## View a message in an open channel

## Update a text message in an open channel

## Delete a message in an open channel

## View the number of messages in an open channel

## View the number of unread messages in an open channel

## Mark the open channel as read

## View an open channel's metadata

## Create metadata for an open channel

## Update an open channel's metadata

## Delete an open channel's metadata

## View an open channel's metacounter

## Create metacounter for an open channel

## Update an open channel's metacounter

## Delete an open channel's metacounter