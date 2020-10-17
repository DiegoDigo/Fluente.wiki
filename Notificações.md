# Notificação

Existem algumas maneiras de validar sua classe, vamos dar uma olhada!

## Começando
A primeira coisa que você precisa fazer é herdar da classe Notifiable, que está no package notification.

```java
import validation.Contract;

public class NotificationTest extends Notifiable {}
```

Agora esta pronto para você usar as notificação em sua classe.

# Adicionando Notificações

Depois de herdado da classe Notificável, você pode usar os métodos AddNotification ou AddNotifications, que adicionarão uma chave / valor à sua classe.

O primeiro parâmetro é a propriedade ou chave e o último é sua mensagem. Aqui está um exemplo:

```java
public Customer(String firstName, String lastName)
{
    if(firstName != "Bruce" && lastName != "Wayne"){
        addNotification("Name", "You're not Batman!");
   }
}

```

Você pode chamar os métodos addNotification(s) em qualquer lugar dentro de sua classe, uma vez que é herdado de Notifiable.


