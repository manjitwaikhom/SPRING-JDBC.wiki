Welcome to the SPRING-JDBC wiki!
As of Spring 3.1 SimpleJdbcTemplate has been deprecated, and most of the features of
	SimpleJdbcTemplate have been integrated into JdbcTemplate, except named parameter which 
	is provided by NamedParameterJdbcTemplate.
	The bottom line is, if you're using SimpleJdbcTemplate is perfectly fine, and there is no rush to upgrade, 
	but for new developments, you should use JdbcTemplate or NamedParameterJdbcTemplate.