Welcome to the examples wiki!

Some JNDI bindings:


```
Hashtable<String, String> jndiProps = new Hashtable<>();
jndiProps.put(Context.INITIAL_CONTEXT_FACTORY, "org.wildfly.naming.client.WildFlyInitialContextFactory");
jndiProps.put(Context.PROVIDER_URL, "http://localhost:8080/wildfly-services");
jndiProps.put(Context.SECURITY_PRINCIPAL, username);
jndiProps.put(Context.SECURITY_CREDENTIALS, password);
MyIntf intf = (MyIntf)context.lookup("myitf/jndiName");
```


```
        final Hashtable<String, String> jndiProperties = new Hashtable<>();
        jndiProperties.put(Context.INITIAL_CONTEXT_FACTORY, "com.sun.jndi.dns.DnsContextFactory");
        final InitialDirContext context = new InitialDirContext(jndiProperties);
        Attributes attributes = context.getAttributes("dns:/redhat.com", new String[] {"A"});

```

