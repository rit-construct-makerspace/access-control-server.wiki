RIT uses Shibboleth SSO for the authentication of all RIT users. Shibboleth communicates via SAML2. This application will be handling SAML via [passport-saml](https://www.passportjs.org). 

SAML Authentication is enabled in **staging** and **production** builds. Development builds will use a simple webpage login. **This development login is NOT secure and should not be used outside of local environments.** 

# Sequence Diagram

![UML User -> Frontend : Go to Makerspace Portal Frontend -> Server : Query signed-in user  alt User already signed in     Server -->o Frontend : Signed-in user object end  Server --> Frontend : ""null"" Frontend -> Server : Redirect browser to ""/login"" Server -> IDP : Redirect browser to\nSSO login page User -> IDP : Sign in w/ RIT credentials IDP -> Server : POST ""/login/callback""\nwith signed-in user stuff Server -> Database : Query for user with matching RIT ID from IDP Database --> Server : Makerspace user information Server -> Server : Set user context for GraphQL Server -> Frontend : Redirect browser to\nMakerspace Portal Frontend -> Server : Query signed-in user Server --> Frontend : Signed-in user object Frontend -> Frontend : If user object is missing fields,\nredirect to first time user setup](http://www.plantuml.com/plantuml/proxy?cache=no&src=https://raw.githubusercontent.com/rit-construct-makerspace/makerspace/master/docs/login.puml)

# Strategy

Tha Application uses [passport-saml](https://www.passportjs.org/packages/passport-saml/) to send SAML2 requests and decrypt responses. passport-saml holds a "strategy" which contains various attributes that alter the SAML request. The strategy necessary for securely communicating with SHibboleth is as follows:
```ts
  const authStrategy = new SamlStrategy(
    {
      //The url to the application's metadata (`ISSUER` in .env)
      issuer: issuer,
      
      //The url where the SAML response will be sent and handled (`CALLBACK_URL` in .env)
      callbackUrl: callbackUrl,

      //The url where the SAML request will be sent (`ENTRY_POINT` in .env)
      entryPoint: entryPoint,

      //The 
      identifierFormat: process.env.ID_FORMAT ?? "",
      decryptionPvk: process.env.SSL_PVKEY ?? "",
      //privateKey: process.env.SSL_PVKEY ?? "",
      cert: process.env.IDP_PUBKEY ?? "",
      //validateInResponseTo: ValidateInResponseTo.never,
      disableRequestedAuthnContext: true,
      signatureAlgorithm: "sha256",
      //wantAssertionsSigned: true,
      digestAlgorithm: "sha256",
  
      // TODO production solution
      acceptedClockSkewMs: 180, // "SAML assertion not yet valid" fix
    },
    (profile: any, done: any) => {
      // your body implementation on success, this is where we get attributes from the idp
      return done(null, profile);
    },
    (profile: any, done: any) => {
      // your body implementation on success, this is where we get attributes from the idp
      return done(null, profile);
    }
  );
```