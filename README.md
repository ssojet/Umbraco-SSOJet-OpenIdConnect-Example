# Umbraco OpenID Connect example package

This example shows how OpenID Connect can be used for members in Umbraco. It's a complete Umbraco solution with a SQLite database. Everything is already configured correct so you can just download the project and run it. 

It's based on the external login providers documentation:<br />
https://docs.umbraco.com/umbraco-cms/reference/security/external-login-providers

There are two versions of this example. The **v13 version** can be found in [`Umbraco-OpenIdConnect-Example.Web`](./Umbraco-OpenIdConnect-Example.Web), which references [`Umbraco-OpenIdConnect-Example.Core`](./Umbraco-OpenIdConnect-Example.Core). The **v14+ version** has been completely rebuilt and can be found in [`Umbraco-OpenIdConnect-Example-v14+`](./Umbraco-OpenIdConnect-Example-v14+), offering full compatibility with Umbraco v14 and above.


**Backoffice credentials:**

|          	|                                      	|
|----------	|--------------------------------------	|
| Username 	| umbraco-openidconnect@mailinator.com 	|
| Password 	| AKXT9fJGqBvKCVK5TqNZ                 	|

**External member credentials:**

|          	|                                      	|
|----------	|--------------------------------------	|
| Username 	| openidconnect-example@mailinator.com 	|
| Password 	| juSp#&uf4a+omLkigIto                 	|

> [!TIP]
> I also created a [fork of the Umbraco Delivery API - member auth demo](https://github.com/jbreuer/UmbracoDeliveryApiAuthDemo). It adds support for external login providers. See this [pull request](https://github.com/jbreuer/UmbracoDeliveryApiAuthDemo/pull/1) for all the changes. You can also find more info in [this blog](https://www.jeroenbreuer.nl/blog/umbraco-headless-member-auth-with-external-login-providers/).

## Getting started
You can watch a getting started video here: <a href="https://youtu.be/cklH7DtRDIQ" target="_blank">https://youtu.be/cklH7DtRDIQ</a>

<a href="https://youtu.be/cklH7DtRDIQ" target="_blank"><img src="./Getting-started.png" height="250"></a>

## Online presentation
You can watch my online presentation here: <a href="https://youtu.be/I4ysh-czrYk" target="_blank">https://youtu.be/I4ysh-czrYk</a>

<a href="https://youtu.be/I4ysh-czrYk" target="_blank"><img src="./Umbraco-Community-Day-External-login-providers.jpg" height="250"></a>

## Important files

All important files that are used for this setup are in the ```Umbraco-OpenIdConnect-Example.Core``` project.

1. <a href="./Umbraco-OpenIdConnect-Example.Core/Provider/OpenIdConnectMemberExternalLoginProviderOptions.cs" target="_blank">OpenIdConnectMemberExternalLoginProviderOptions.cs</a><br />
This file is used to setup the auto link options.
2. <a href="./Umbraco-OpenIdConnect-Example.Core/Extensions/UmbracoBuilderExtensions.cs" target="_blank">UmbracoBuilderExtensions.cs</a><br />
Extensions used to setup OpenID Connect and the related events.
3. <a href="./Umbraco-OpenIdConnect-Example.Core/Controllers/ExternalLogoutController.cs" target="_blank">ExternalLogoutController.cs</a><br />
A new controller used for logout on the external login provider.

## Short demo
![Umbraco OpenID Connect demo](./Umbraco-OpenID-Connect-demo.gif)

## SSOJet Integration

This project demonstrates integration with [SSOJet](https://ssojet.com), a modern OpenID Connect (OIDC) authentication provider that simplifies user authentication and single sign-on for your applications.

### What is SSOJet?

SSOJet is a comprehensive authentication platform that provides:
- **OpenID Connect (OIDC) Support** - Industry-standard authentication protocol
- **Easy Integration** - Quick setup with any OIDC-compatible application
- **Secure Authentication** - Enterprise-grade security for your users
- **User Management** - Built-in user management and profile handling
- **Customizable Login Experience** - Branded login pages and flows

### Configuration

The Client ID and Client Secret are already <a href="./Umbraco-OpenIdConnect-Example.Web/appsettings.json#L30" target="_blank">configured</a> in this example project. Normally the Client Secret should not be in Github, but these settings are only used in this demo so it's ok they are public.

### Useful Resources

- **[SSOJet Official Website](https://ssojet.com)** - Learn more about SSOJet's features and pricing
- **[SSOJet Documentation](https://docs.ssojet.com)** - Complete integration guides and API reference
- **[SSOJet OIDC Setup Guide](https://docs.ssojet.com/en/how-to-guides/sso/oidc-sso-connection/)** - Step-by-step OIDC configuration
- **[SSOJet Dashboard](https://portal.ssojet.com)** - Manage your applications and users
- **[OpenID Connect Specification](https://openid.net/connect/)** - Learn about the OIDC protocol

### Getting Your Own SSOJet Account

To use SSOJet with your own Umbraco application:

1. Sign up for a free account at [https://ssojet.com](https://ssojet.com)
2. Create a new application in the SSOJet dashboard
3. Configure your redirect URIs (e.g., `https://yourdomain.com/umbraco-signin-oidc`)
4. Copy your Client ID and Client Secret
5. Update the `appsettings.json` file with your credentials

<img src="./ssojet.png">