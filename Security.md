

Main configuration settings are located in package com.staffapp.backend.config;WebSecurityConfig.java

The spring security allows using only "/registration/**" endpoint without authentication.

Start page automatically redirect users to /login view

    *    protected void configure(HttpSecurity http) throws Exception {
    *         http
    *                 .csrf().disable()
    *                 .authorizeRequests()
    *                     .antMatchers("/registration/**")
    *                     .permitAll()
    *                 .anyRequest()
    *                 .authenticated().and()
    *                 .formLogin();
    *     }

