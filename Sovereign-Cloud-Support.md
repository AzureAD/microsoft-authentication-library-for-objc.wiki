If developer wants to support accounts from sovereign cloud, e.g. German cloud Blackforest, Chinese cloud Mooncake, etc., two things need to be done:


1. The following parameter must be passed as extra query parameter for the interactive acquire token call:

   `instance_aware : true`

   Otherwise undefined behavior might happen if user tries to log in an account from sovereign cloud.

2. There will be an `authority` property in the `MSALResult` returned in the above call. It may be different from the authority provided by developer. 

   Developer should use such an `authority` for subsequent silent acquire token call.