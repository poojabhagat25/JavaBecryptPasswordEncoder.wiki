## **BCryptPasswordEncoder to hash a password**

In this project I showed how to implement BCryptPasswordEncoder to hash a password and perform a login authentication in Spring Security.    

* Maven dependency:    

`<!-- Spring Security -->    `

		<dependency>    
			<groupId>org.springframework.security</groupId>    
			<artifactId>spring-security-web</artifactId>    
			<version>4.0.0.RELEASE</version>    
		</dependency>    

		<dependency>    
			<groupId>org.springframework.security</groupId>    
			<artifactId>spring-security-config</artifactId>    
			<version>4.0.0.RELEASE</version>    
		</dependency>

* Generate a BCrypt Password:    
`//Java Code`

                import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;

                public class PasswordEncoderGenerator implements PasswordEncoder {
                	public String encryptPassword(String plainTextPassword) {
			      BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
			      String hashedPassword = passwordEncoder.encode(plainTextPassword);
			      return hashedPassword;
	               }
                }