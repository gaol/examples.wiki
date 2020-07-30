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

```
        final Hashtable<String, String> jndiProperties = new Hashtable<>();
        jndiProperties.put(Context.INITIAL_CONTEXT_FACTORY, "com.sun.jndi.ldap.LdapCtxFactory");
        jndiProperties.put(Context.PROVIDER_URL, "ldap://ldap.corp.redhat.com");
        BasicControl control = new BasicControl(UUID.randomUUID().toString());
        final InitialDirContext context = new InitialLdapContext(jndiProperties, new Control[] { control });
        final String filter = "uid=lgao";
        SearchControls searchControls = new SearchControls();
        searchControls.setSearchScope(SearchControls.SUBTREE_SCOPE);
        NamingEnumeration<SearchResult> result = context.search("ou=users,dc=redhat,dc=com", filter, searchControls);
        while (result.hasMoreElements()) {
            SearchResult r = result.nextElement();
            System.out.println("SearchResult: " + r.getAttributes().get("mail"));
        }
        context.close();
```

