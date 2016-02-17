Welcome to the ContactEmbedView wiki!

The ContactEmbedView works like a customization of MultAutoCompleteTextView.
It allows you to select your contacts with an interface gmail app's like. 

How to use: soon! 

First add read contact permission on your manifest file:  

    <uses-permission android:name="android.permission.READ_CONTACTS" />

After that put the following component on your layout file 

     <com.viewutils.sergiosilvajr.customview.view.ContactPicker
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        />