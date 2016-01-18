## Free VS Pro
Every month, a new monthly trial of the PRO Version is available to let you evaluate all its features without limitations.

Learn more about the **[PRO Version][pro_external]**

## Setup License
Upon purchase completion, an email will be sent with your license key information.
```csharp
// using Z.EntityFramework.Plus; // Don't forget to include this.

string licenseName = //... PRO license name
string licenseKey = //... PRO license key

EntityFrameworkPlusManager.AddLicense(licenseName, licenseKey);
```

## Recommendation
- Use the config file to store your license name and license key.
- **Web App:** Use Application_Start in global.asax to activate your license.
- **WinForm App:** Use the main thread method to activate your license.

[getting_started]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Home
[eval_compile]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Eval-Compile
[eval_execute]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Eval-Execute
[extension_methods]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/Extension-Methods
[evalmanager]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalManager
[evalcontext]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext
[evalcontext_register_unregister]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext-Register-&-Unregister
[evalcontext_options]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/EvalContext-Options
[pro_license]: https://github.com/zzzprojects/Eval-Expression.NET/wiki/PRO-License
[pro_external]: http://eval-expression.net/#pro
[website]: http://eval-expression.net/
