* To connect with the database, Hibernate needs the following configuration details of the DataSource    
    `@Bean`    
   `public DataSource dataSource() {`    
   `DriverManagerDataSource dataSource=new DriverManagerDataSource();`    
   `dataSource.setDriverClassName(JDBC_DRIVER_CLASS);    // org.h2.Driver`    
   `dataSource.setUrl(JDBC_URL);    //jdbc:h2:tcp://localhost/~/test`    
   `dataSource.setUsername(JDBC_USERNAME);   //sa`    
   `dataSource.setPassword(JDBC_PASSWORD);   //abc`     
   `}'    

* We need to create a Session and pass the datasource to the Session object    
    `@Bean`    
    `public SessionFactory sessionFactory(DataSource dataSource) {`    
    `LocalSessionFactoryBuilder builder = new LocalSessionFactoryBuilder(dataSource);`    
    `builder.addProperties(hibernateProperties());`    
    `builder.scanPackages("com.techlook.mks.model");`    
    `return builder.buildSessionFactory();`
    `}`    

* Now we define the properties for the Hibernate    
    `private Properties hibernateProperties() {`    
    `Properties properties = new Properties();`    
    `properties.put("hibernate.dialect", "org.hibernate.dialect.H2Dialect");`    
    `properties.put("hibernate.show_sql", "true");`    
    `properties.put("hibernate.format_sql", "true");`    
    `properties.put("hibernate.hbm2ddl.auto", "update");`    
    `properties.put("hibernate.lazy", "false");`    
    `return properties;`    
    `}` 

* In order to begin the transaction, we need to define it in the configuration file    
    `@Bean`    
    `public HibernateTransactionManager transactionManager(SessionFactory sessionFactory) {`    
    `HibernateTransactionManager txManager = new HibernateTransactionManager();`    
    `txManager.setSessionFactory(sessionFactory);`    
    `return txManager;`    
    `}`