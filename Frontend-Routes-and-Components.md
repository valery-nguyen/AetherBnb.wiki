# Frontend Routes
Our components are organized as follows:

* `Root`
  - `App`
    - `Header`
    - (main component goes here)
    - `Side Nav`

The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  - `Splash`
* `/login`
  - `SessionForm`
* `/signup`
  - `SessionForm`
* `/channels/:channelName` (Protected, require membership)
  - `MessageIndex`
  - `MessageIndexItem`
* `/channels/:channelName/messages/new`
  - `MessageForm`
* `/channels/:channelName/messages/:messageId`
  - `MessageShow`
* `/channels/:channelName/messages/edit`
  - `MessageForm`
* `/users/:userId`
  - `ProfileComponent`