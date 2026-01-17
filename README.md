### Authentication : 
- AAA Framework(authentication, authorization, accounting)
-- authentication ask who are you, authorization ask what permission you have, accounting takes user activity
-- Two ways to authorize : RBAC & ABAC
- RBAC : role based access control , where user gets access based on their role
- ABAC : attribute based access control , where user gets some permission dynamically like user will get permission in 9-12 am and with some other conditions 

- token : stateless , easy to scale

- season : stateful & admin can ban and revoke user token, not easy to scale because it requires db