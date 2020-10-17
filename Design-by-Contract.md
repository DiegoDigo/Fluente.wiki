# Criação de contratos
Podemos criar contratos usando a classe Contrato, e combiná-lo com o método AddNotifications, para criar um contrato e adicionar usá-lo ao mesmo tempo, conforme mostrado abaixo:

```java

public Customer(String firstName, String lastName)
{
    addNotifications(new Contract()
        .hasMaxLen(firstName, 40, "FirstName", "Name should have no more than 40 chars")
        .hasMinLen(firstName, 3, "FirstName", "Name should have at least 3 chars")
    );
}
```

Aqui está outro exemplo, usando Contract, AddNotifications e Valid:

```java 

public void ChangeCustomerName(String firstName)
{
    addNotifications(new Contract()
        .hasMaxLen(firstName, 40, "FirstName", "Name should have no more than 40 chars")
        .hasMinLen(firstName, 3, "FirstName", "Name should have at least 3 chars")
    );

    if (valid){
        this.firstName = firstName;
    }
}
```