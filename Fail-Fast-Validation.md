# Fail Fast Validations

Você pode usar para explicitar que uma classe deve ter um método Validate e usá-lo para falhar antes mesmo de você chegar ao seu Domínio e Regras de Negócio.

Vamos implementar:

```java

public class CreateCustomerCommand extends Notifiable
{
    public String firstName;
    public String lastName;

    public void validate()
    {
        addNotifications(new Contract()
            .hasMaxLen(this.firstName, 40, "FirstName", "Name should have no more than 40 chars")
            .hasMinLen(this.lastName, 3, "FirstName", "Name should have at least 3 chars")
        );
    }
}

```

Agora podemos usar o método Validate e verificar se nosso comando é inválido, conforme mostrado a seguir:


```java
void Create(CreateCustomerCommand command)
{
    command.validate();
    if (command.invalid){
        return;
    }
        
    Customer customer = new Customer(command.getFirstName(), command.getLastName());
    Orderorder = new Order(customer);
    // ...
}
```