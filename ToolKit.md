## Methods

* [Evironment](#environment)

### Environment

**Methods:**

- `get_environment()`
  - Returns value of `WP_ENV`, if defined (for example, in wp-config.php)
  - Returns value of environmental variable `ENVIRONMENT`, if defined. Supports [phpdotenv](https://github.com/vlucas/phpdotenv).
  - Default return of "production" when no variables are set.
- `is_production()` - Returns true if `get_environment()` == "production", else false.

**Setting Environment/Environmental Variables:**

For example, if you wanted to set the development environment to "development" or "staging," you could:

1. In wp-config.php: `define( 'WP_ENV', 'staging' );`
2. Create a `.env` file in your WordPress (or plugin/theme, if supported) root containing: `ENVIRONMENT=staging`. You may also set **any other** environmental variables in the `.env` file(s) as desired ([reference](https://github.com/vlucas/phpdotenv)).
3. Define the environmental variable `ENVIRONMENT` in your OS.

The choices of the using "production," etc string values and `.env` files was chosen to be compatible with [Sage](https://roots.io/switch-environments-wordpress-admin-bar/) and [Roots](https://roots.io/switch-environments-wordpress-admin-bar/) conventions.

**Order of Operations:**

This order can be useful for testing. Although the `WP_ENV` constant _always_ takes precedence over anything else, if absent and **if supported by your plugin/theme**, you could set `ENVIRONMENT=production` in your _WordPress root_ `.env` but set `ENVIRONMENT=development` in your _plugin/theme's_ `.env`.

This would allow you to test the site in production mode, however, keep the plugin/theme in development mode (which, as another example, you may have configured not to cache scripts/certain variables in non-production mode).