Server administration is originally handled by the bot but requires additional configuration. When the the bot joins the server it will create a `Student` and `Staff` role which will be used for verified users. These roles have no permissions and it is up to you to add those permissions. It is recommended to remove send messages from `@everyone` and instead require users to be verified in order to send messages.


If you these roles are not created please kick and re-add the bot to the server. If you do this once roles are created the bot **will** create new roles when it joins.