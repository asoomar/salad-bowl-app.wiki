### Overview
This page shows how to create, remove, and update Salad Bowl promotions. Promotions are controlled through Firebase and are shown after players finish a game and click 'Go Home'. The promotion is shown in a modal and you have the option for them to enter their email. Once a player successfully submits their info, the promotion will no longer be shown to the player until a new promotion that asks for email is made.

These promotions are fully separated from the app logic. This means that once we update a promotion, every device will have access to the latest changes immediately without them having to update their app or without OTA updates. This is possible because the application always knows to check for a promotion and depending on what values are stored on our end, the application performs the necessary actions.

### Usage
Firebase Firestore is where the promotions are created and updated. They are located in the `messages` collection under the `gameFinish` document. There is a field titled `promotion` where you will make the changes. There are a few attributes that you control in order to edit the current promotion, which include `enable`, `title`, `message`, `askEmail`, and `promotionId`.

#### **`enable`**
* This attribute takes in a boolean value and indicates if the application should show a promotion or not. 

#### **`title`**
* This attribute takes in a string value and this the title that is shown in the promotion modal to the user.

#### **`message`**
* This attribute takes in a string value and this the message that is shown in the promotion modal to the user.

#### **`askEmail`**
* This attribute takes in a boolean value and indicates if the promotion should ask for the player's email. 
* Anytime we ask for the player's email, we require them to check a box to ensure they are at least 13 years old

#### **`promotionId`**
* This attribute takes in a string value and specifies which promotion this is.
* Anytime we create a new promotion, we must update the promotionId to something new so that everyone will see this promotion. 
* If this is not changed, then people who submitted their info previously will not know this is a new promotion and will assume that it was already shown to the player.

### Sample
|Input|Output|
|---|---|
|![Screen Shot 2020-07-09 at 2 08 31 AM](https://user-images.githubusercontent.com/17941220/87010438-2e06c800-c18c-11ea-8f13-40934b346fb5.png)|<img width="287" alt="Screen Shot 2020-07-09 at 2 10 23 AM" src="https://user-images.githubusercontent.com/17941220/87010447-30692200-c18c-11ea-82d5-1c53067bb559.png">|