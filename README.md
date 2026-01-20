# Security implementation - Best Practices

**Optimisation Techniques**

- Multi-factor authentication

- Hardware security modules

- Zero-trust architecture

**Authentication Flow**

``` 
1. Frontend: Login form submission
2. Backend: Validate credentials → Generate JWT
3. Frontend: Store token in localStorage (with encryption)
4. Subsequent requests: Add Authorization header
5. Backend: Validate JWT on each request
6. WebSocket: Send token in connection header
```

**Security Best Practices**
```
// Backend SecurityConfig.java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .cors(Customizer.withDefaults())
            .csrf(AbstractHttpConfigurer::disable)
            .sessionManagement(session -> session
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/auth/**").permitAll()
                .requestMatchers("/ws/**").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .addFilterBefore(jwtFilter, UsernamePasswordAuthenticationFilter.class)
            .build();
    }
}
```


```
// Backend SecurityConfig.tsx
```
**Frontend Security**
```
// ProtectedRoute.tsx
const ProtectedRoute = ({ children }: { children: ReactNode }) => {
  const { isAuthenticated } = useAuth();
  
  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }
  
  return children;
};

// HTTP Interceptor for adding tokens
axios.interceptors.request.use((config) => {
  const token = localStorage.getItem('auth_token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```
**Cloud**

**DB**

**CI/CD**

**DevOps**

**DevSecOps**
