Here is a list of endpoints not yet implemented. Some are not implemented as they are handled by the Gateway, some are not implemented as they require more thought and some are not implemented because I am just lazy.

## Guild Endpoints
|   Endpoint	|   Implementation	|   Reason	|   Priority Planned |
|---	|---	|---	|---	|
| Create Guild | CreateGuild | Not yet implemented | yes |
| Get Guild | FetchGuild | Gateway Events* | no |
| Get Guild Channels | FetchGuildChannels | Gateway Events* | no |
| Modify Guidl Channel Positions | ModifyChannelPositions | Needs some more thought on how to implement | yes |
| Get Guild Member | FetchGuildMember | Gateway Events* | no |
| List Guild Members | FetchGuildMembers | Gateway Events* | no |
| Add Guild Member | AddGuildMember | Requires oAuth. This library is about bots, not users. | no |
| Get Guild Roles | FetchGuildRoles | GatewayEvents* | no |
| Modify Guild Role Positions | ModifyRolePositions | Needs some more thought on how to implement | yes |
| Get Voice Regions | FetchVoiceRegions | This library does not handle any sort of Voice | no |
| Get Guild Intergrations | | Intergration** | yes |
| Create Guild Intergrations | | Intergration** | yes |
| Modify Guild Intergrations | | Intergration** | yes |
| Delete Guild Intergration | | Intergration ** | yes |
| Sync Guild Intergration | | Intergration** | yes |
| Get Guild Embed | FetchGuildEmbed | Don't fully know what Guild Embeds are and from my understanding are not nessary. | yes |
| Modify Guild Embed | ModifyGuildEmbed | ^^ Same as above ^^ | yes |


*`Gateway Events` mean that any changes are automatically reflected because of Gateway Events. There are implementation of most of these methods, but they do not use REST calls.

**`Intergrations` means I have no clue what intergrations are. I will get around to it eventually.

## User
|   Endpoint	|   Implementation	|   Reason	|   Priority Planned |
|---	|---	|---	|---	|
| Get Current User | FetchCurrentUser | Gateway Event* | no |
| Get User | FetchUser | NYI | high priority |
| Modify Current User | | NYI | high priority |
| Get Current User Guilds | FetchCurrentUserGuilds | Gateway Event* | no |
| Leave Guild | Leave | Should a bot be really allowed to leave a guild? I am not sure | maybe |
| Get User DM | FetchUserDM | Gateway Event* | no |
| Create DM | CreateDM | NYI - DM havn't been handled correctly yet | high priority |
| Create Group DM | CreateGroupDM | NYI - DM havn't been handled correctly yet | high priority |
| Get User Connections | FetchConnections | Requires oAuth Scope | no |


*`Gateway Events` mean that any changes are automatically reflected because of Gateway Events. There are implementation of most of these methods, but they do not use REST calls.