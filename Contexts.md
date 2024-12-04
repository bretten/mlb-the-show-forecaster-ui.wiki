The following contexts keep state throughout the application's lifecycle.

# AuthContext
Keeps track of the currently authenticated user:
 - Their username
 - Their role

# LayoutContext
Tracks state that applies to the layout.
 - `IsLoading` - Is any component in the app loading anything? If so, this is used to show an overlay

# SeasonContext
The data in the ASP.NET Core app is split into seasons, so this determines which dataset we are looking at.

# SignalRContext
Keeps an active connection to the ASP.NET Core's SignalR Hub so that we can get real-time updates on job statuses.

