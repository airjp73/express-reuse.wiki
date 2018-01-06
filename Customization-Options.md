# Customization Options

There are a couple ways to customize `express-reuse`. These are:

* [Using the `options` object](#options-object)
* [Replacing the `database`, `mailer`, or `encrypt` modules.](#replacing-modules)
* [Adding your own modules](#adding-modules)

## Options object

This is the simplest way to customize `express-reuse`, but it's also the least powerful. The options object get's passed to `express-reuse` here:

```javascript
app.use("/auth", expressReuse({
  //options
})
```

Below are all the options that are available with the default setup of `express-reuse`. If you're using custom strategies or modules, those may accept other options that you can place in the options object. Information about that should be in the documentation for those modules.

### Database Options

**userModel**

This option is **required** in order to use the default database. It should be a mongoose model for your user data.

### Email Options
**emailOptions**

This option is **required** in order to use the default email system. It should be an object containing the emailOptions to send to a new [`email-templates`](https://github.com/niftylettuce/email-templates) `Email` instance.

**noEmail**

`default` false

Set to true if you don't want any transactional emails.

**logEmails**

`default` true

If set to true, will `console.log` every time an email is sent successfully.

## Replacing modules

A much more powerful way to customize `express-reuse` is to swap out one of the default modules for a custom one. There are three modules you can replace:

* [`database`](https://github.com/airjp73/express-reuse/wiki/Using-a-database-other-than-mongoose)
  * Use `express-reuse` with almost any database setup.
* `mailer`
  * Use `express-reuse` with almost any email system.
* `encrypt`
  * The default encryption is pretty basic. If you need more than that, swap this out!

For instructions on how to create a replacement module that is compatible with pre-made strategies, click on the links above.

If you already have a custom module, swapping it in is pretty easy:

```javascript
var expressReuse = require('express-reuse')

expressReuse.useDatabase   ( /* your module */ )
expressReuse.useMailer     ( /* your module */ )
expressReuse.useEncryption ( /* your module */ )
```

`useDatabase`, `useMailer`, and `useEncryption` also check that your module is compatible with pre-made strategies. If you're making you're making your own strategy and want to completely change the behavior of these modules, that is possible too.

```javascript
var expressReuse = require('express-reuse')

expressReuse.useModule({
  database: /* your module */,
  mailer:   /* your module */,
  encrypt:  /* your module */
})
```

`useModule` does not check for compatibility. For most use cases, it is recommended to stick with `useDatabase`, `useMailer`, and `useEncryption`.

## Adding modules

What if you're creating your own strategies and you need more than those three modules? Simply add your own module!

```javascript
var expressReuse = require('express-reuse')

expressReuse.useModule({
  yourCustomModule: /* your module */
})
```

`yourCustomModule` will now be accessible from within your strategies!


## Additional Reading

Now you're ready to create your own strategies! Read about that here. (under construction)
