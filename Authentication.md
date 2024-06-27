RIT uses Shibboleth SSO for the authentication of all RIT users. Shibboleth communicates via SAML2. This application will be handling SAML via [passport-saml](https://www.passportjs.org). 

SAML Authentication is enabled in **staging** and **production** builds. Development builds will use a simple webpage login. **This development login is NOT secure and should not be used outside of local environments.** 

# Sequence Diagram

![UML User -> Frontend : Go to Makerspace Portal Frontend -> Server : Query signed-in user  alt User already signed in     Server -->o Frontend : Signed-in user object end  Server --> Frontend : ""null"" Frontend -> Server : Redirect browser to ""/login"" Server -> IDP : Redirect browser to\nSSO login page User -> IDP : Sign in w/ RIT credentials IDP -> Server : POST ""/login/callback""\nwith signed-in user stuff Server -> Database : Query for user with matching RIT ID from IDP Database --> Server : Makerspace user information Server -> Server : Set user context for GraphQL Server -> Frontend : Redirect browser to\nMakerspace Portal Frontend -> Server : Query signed-in user Server --> Frontend : Signed-in user object Frontend -> Frontend : If user object is missing fields,\nredirect to first time user setup](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/rit-construct-makerspace/makerspace/master/docs/login.puml)

# Strategy

