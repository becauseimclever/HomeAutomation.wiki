# Rooms
Rooms are the basic unit of organization for this project. Rooms contain Devices, and devices report data or perform actions. This is the starting premise for everything.

## Members
`Id` [Guid](https://docs.microsoft.com/en-us/dotnet/api/system.guid?view=netcore-3.0)

`Name` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string?view=netcore-3.0)

`Status` [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean?view=netcore-3.0)

`Devices` [IEnumerable](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=netcore-3.0) of [Device]()