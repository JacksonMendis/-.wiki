```java
transactionalExecutor.transactionForNew(new Function<T, R>() {
                @Override
                public R apply(T input) {
                   R returnType = doSomething(input);
                    return returnType;
                }
            }, insert);
```

transactionForNew


```java

  public <T, R> R transactionForNew(Function<T, R> function, T input) {
        return function.apply(input);
    }

```

``` java
Function<BizAccountCreateInput, ICUserOpenId> function = input1 -> initCreate(input1);
```

