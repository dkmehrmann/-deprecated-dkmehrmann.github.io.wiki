Repo: https://github.com/dkmehrmann/pyMessage

* Make unencrypted itunes backup

Messages:
```
Andrews-MacBook-Pro:~ andrew$ sqlite3 ~/Library/Application\ Support/MobileSync/Backup/44df4b8f8399beb6b4e374c33b0ff75e603c06c9/3d/3d0d7e5fb2ce288813306e4d4636395e047a3d28 
SQLite version 3.19.3 2017-06-27 16:48:08
Enter ".help" for usage hints.
sqlite> .tables
_SqliteDatabaseProperties  kvtable                  
attachment                 message                  
chat                       message_attachment_join  
chat_handle_join           message_processing_task  
chat_message_join          sync_deleted_attachments 
deleted_messages           sync_deleted_chats       
handle                     sync_deleted_messages    
```

Lets copy somewhere docker can see it

```
Andrews-MacBook-Pro:~ andrew$ cp -r  ~/Library/Application\ Support/MobileSync/Backup/44df4b8f8399beb6b4e374c33b0ff75e603c06c9/3d/3d0d7e5fb2ce288813306e4d4636395e047a3d28 ~/work/notebooks/chat.db
```

Contacts?
```
cp -r  ~/Library/Application\ Support/MobileSync/Backup/44df4b8f8399beb6b4e374c33b0ff75e603c06c9/31/31bb7ba8914766d4ba40d6dfb6113c8b614be442 ~/work/notebooks/contacts.db
```

iPython tip of the day: Shift+Tab shows function signature!!!!!!!!