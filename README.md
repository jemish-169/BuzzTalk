# BuzzTalk

Android social media app with profiles, connections, a post feed, hashtags, notifications, and real-time chat. Companion backend: [BuzzTalk-Backend](https://github.com/jemish-169/BuzzTalk-Backend).

## Features

- Account login and registration for users, universities, and companies.
- Follow users or send and accept connection requests.
- Like, comment on, share, tag, and filter posts; browse posts by hashtag.
- Real-time chat and video calling with connections.
- Push notifications for new messages and tags.

## Tech stack

- Kotlin, Android Views (XML), ViewBinding, Material Components, ConstraintLayout
- Navigation Component (Safe Args), Hilt, Firebase Cloud Messaging
- Retrofit / backend REST API (`BuzzTalk-Backend`)

## Setup

- Android 5.0 (`minSdk 21`) or newer; `compileSdk` / `targetSdk` 32.
- Supply a development Firebase project (`google-services.json`) and point the API client at a running `BuzzTalk-Backend` instance.
- Open the repository in Android Studio and run the `app` module.

## Screenshots

<table>
  <tr>
    <td align="center"><b>Onboarding</b><br><img src="https://user-images.githubusercontent.com/95186825/224481805-3a5d53f5-8740-45b2-9558-38771cb67491.jpg" width="250"/></td>
    <td align="center"><b>SignUp</b><br><img src="https://user-images.githubusercontent.com/95186825/224481811-bd5fc264-b137-400e-864e-188758ba5d31.jpg" width="250"/></td>
    <td align="center"><b>LogIn</b><br><img src="https://user-images.githubusercontent.com/95186825/224481820-bda1d7f4-8522-43fb-9382-b81b39cde7aa.jpg" width="250"/></td>
  </tr>
  <tr>
    <td align="center"><b>Set Name</b><br><img src="https://user-images.githubusercontent.com/95186825/224481825-d8de4019-a9b9-40ed-bd17-83e590cf7192.jpg" width="250"/></td>
    <td align="center"><b>Set Email</b><br><img src="https://user-images.githubusercontent.com/95186825/224481830-139031fb-ec1f-4f26-9876-a954ba1d4ff5.jpg" width="250"/></td>
    <td align="center"><b>Set Password</b><br><img src="https://user-images.githubusercontent.com/95186825/224481833-ab515853-3cdb-4131-b22f-f21b146ab282.jpg" width="250"/></td>
  </tr>
  <tr>
    <td align="center"><b>User's Feed</b><br><img src="https://user-images.githubusercontent.com/95186825/224481847-7b6a25f5-12d9-4a5e-97ef-8d254dcad637.jpg" width="250"/></td>
    <td align="center"><b>User Profile</b><br><img src="https://user-images.githubusercontent.com/95186825/224481866-09b9be20-66cb-41fc-9c98-4b5c748f49ce.jpg" width="250"/></td>
    <td align="center"><b>Post content from here</b><br><img src="https://user-images.githubusercontent.com/95186825/224481871-cf431baf-1403-44bb-a2f9-cc42d920b6c4.jpg" width="250"/></td>
  </tr>
  <tr>
    <td align="center"><b>All post with same Hashtag</b><br><img src="https://user-images.githubusercontent.com/95186825/224481944-be8f5913-0351-4f85-9056-fab055eb5b00.jpg" width="250"/></td>
    <td align="center"><b>Notification</b><br><img src="https://user-images.githubusercontent.com/95186825/224481947-d4c0a465-6592-4ef0-aeb0-3b121111f505.jpg" width="250"/></td>
    <td align="center"><b>Filter on Post</b><br><img src="https://user-images.githubusercontent.com/95186825/224481953-79f9a476-4831-4c57-a54e-47baea181b1d.jpg" width="250"/></td>
  </tr>
  <tr>
    <td align="center"><b>User Connections</b><br><img src="https://user-images.githubusercontent.com/95186825/224481893-513433de-c8d2-494c-bc1f-571a08985dc1.jpg" width="250"/></td>
    <td align="center"><b>User Following</b><br><img src="https://user-images.githubusercontent.com/95186825/224481902-a960661a-8f89-4453-b729-d14dee76bbb8.jpg" width="250"/></td>
    <td align="center"><b>User Followers</b><br><img src="https://user-images.githubusercontent.com/95186825/224481911-1c95ccdf-cfdd-4c1c-b9b4-1ac60ce684e1.jpg" width="250"/></td>
  </tr>
  <tr>
    <td align="center"><b>Connection request</b><br><img src="https://user-images.githubusercontent.com/95186825/224481974-2a1d495c-26fc-4790-be85-8220a1c318e2.jpg" width="250"/></td>
    <td align="center"><b>Search User</b><br><img src="https://user-images.githubusercontent.com/95186825/224481976-4b13c89d-2395-48e5-b460-52c8a6ffd85a.jpg" width="250"/></td>
    <td align="center"><b>Chat with connection</b><br><img src="https://user-images.githubusercontent.com/95186825/224481971-5e64286f-dc87-474a-b601-611f3588ca8d.jpg" width="250"/></td>
  </tr>
</table>
