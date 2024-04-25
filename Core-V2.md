# Core V2
A new Android Core will be build as fundamental part in the new way of working, supporting multi-module Jetpack-Compose pojects.

## Action Plan
We will start with an MVP and will actively build on this MVP with new releases to improve the code quality and development efficiency for our projects.

## Requirements
### MVP
#### Core
* CoreApp
* Base
> * BaseViewModel
> * BaseUiState (loading)?
> * BaseScreen (EventFlow collect)?

#### Component Library
* TextInput
* DataRow

#### Data
* Networking (Retrofit / Ktor?)
> * BaseRepository
> * BaseService
> * BaseRestClient

* Room
> * BaseEntity
> * BaseRoomDao

#### Extensions (preferably not a seperated package but implemented in the correct parent directory)
* DateTimeTypeConverter



## Planned
* Paging
* Sample
* Validation
* Testing
* GsonManager

## Ideation
File template for screen, vm, action, event


