this document describes how a developer can create a new column to be added to the app.

### Design

for this guide we'll assume a column that lists all the donations given to aragalaya online.
so each card in this column would have 
1. donator name
2. donation amount
3. the time the donation is made
4. a comments section


<image of the design>

the completed code for this guide will be available in the **dev guide** branch.

### Configuring a new column

the configuration for a new column is in lib/config/column-config.js

```
export const COLUMNS = [
    {
        title: [
            'දැන්වීම් පුවරුව', 
            'Bulletin board', 
            'அறிவிப்பு பலகை'
        ],
        icon: 'fa-solid fa-file-lines',
        height: '200px',
        type: 'bulletin',
    },
    {
        title: [
            'මත විමසීම්', 
            'Polls', 
            'தேர்தல்கள்'
        ],
        icon: 'fa-solid fa-check-to-slot',
        height: '300px',
        type: 'poll'
    },
]
```
