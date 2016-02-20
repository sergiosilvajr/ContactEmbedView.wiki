# Welcome to the ContactEmbedView wiki!

It is like a customization of MultAutoCompleteTextView, but only for contacts.

This repo contains a contact picker view for android systems. It looks like the gmail's equivalent
This is a free repo under development

This UI component will work to select contacts from our the Android user agenda and show it on a beaultiful way (like Gmail App does when you are composing an email).

Basically we have two approaches:

## 1 - When you need only select one contact.

The gif below shows the current state of our component.

![](https://github.com/sergiosilvajr/ContactEmbedView/blob/master/CustomView/app/repoimgfiles/component.gif)


## 2 - When you need select more than one contact.

Under development.. please, be patient.

ps: This component is available only on Android Systems. iOS version is also under development.


## How to use: 

First add read contact permission on your manifest file:  

    <uses-permission android:name="android.permission.READ_CONTACTS" />

After that put the following component on your layout file 

     <com.viewutils.sergiosilvajr.customview.view.ContactPicker
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        />