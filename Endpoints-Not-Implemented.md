Here is a list of endpoints not yet implemented. Some are not implemented as they are handled by the Gateway, some are not implemented as they require more thought and some are not implemented because I am just lazy.

## Guild Endpoints
|   Endpoint	|   Implementation	|   Reason	|   Planned	|
|---	|---	|---	|---	|
| Create Guild | CreateGuild | Not yet implemented | yes |
| Get Guild | FetchGuild | Gateway Events* | no |
| Get Guild Channels | FetchGuildChannels | Gateway Events* | no |
| Modify Guidl Channel Positions | ModifyChannelPositions | Needs some more thought on how to implement | yes |
| Get Guild Member | FetchGuildMember | Gateway Events* | no |
| List Guild Members | FetchGuildMembers | Gateway Events* | no |

*`Gateway Events` mean that any changes are automatically reflected because of Gateway Events. There are implementation of most of these methods, but they do not use REST calls.