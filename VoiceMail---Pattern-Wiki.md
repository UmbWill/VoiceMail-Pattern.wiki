# VoiceMail-Pattern
## A new pattern idea: VoiceMail Pattern

The problem was simple: it was not possible use the Producer-Consumer Pattern because Consumer could not be always "online". In those cases we have to save the "products" somewhere. But how does the Consumer can know about these products? With a **VoiceMail**!

In this pattern there are lots of **Producers** and one **Customer**(changed from consumer).

### Normal case: Customer is at home

![NormalCase Diagram](https://user-images.githubusercontent.com/56282691/66615079-531ed800-ec06-11e9-9d08-6f78ed166a6b.png)

Following the diagram it is possible understand the situation:
1. Producer complete his task and try to call the customer to deliver the final product.
2. Customer is at home, phone rings and someone will answer it.
3. Producer can deliver to Customer the product.
4. Customer stores it or whatever he wants.

In example-code Producer try to call Customer via socket, if the connection will be complete than send the message (via socket, just for test).

### Abnormal case: Customer not at home

For some reason could be that the Customer process will not be ready/online or simple not started yet.
In this case we don't want lose the product, and we want store it somewhere and leave inside the Customer's VoiceMail a message ("ProductName", "Message").
![AfterAbnormalCase Diagram](https://user-images.githubusercontent.com/56282691/66615014-0c30e280-ec06-11e9-8111-e9b97509dded.png)

Following the diagram it is possible understand the situation:
1. Producer complete his task and try to call the customer to deliver the final product.
2. Customer is not at home! Phone rings... no answer.
3. Producer can't deliver to Customer the product, in this case will leave a message inside VoiceMail.
4. Producer leaves a message inside VoiceMail. "VoiceMail LED" will be set to True, messages are present inside.

### After Abnormal Case: Customer come back

Customer come back and see the messages inside the VoiceMail. After read it, he can take the proper action.

![AbnormalCase Diagram](https://user-images.githubusercontent.com/56282691/66615135-79447800-ec06-11e9-8ab0-ffa05d747d9b.png)  

Following the diagram it is possible understand the situation:
1. Customer come back and see that there are messages inside the VoiceMail.
2. Read the messages.
3. Clear the VoiceMail. "VoiceMail LED" will be set off.





 