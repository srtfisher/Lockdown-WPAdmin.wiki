If you have forgotten your login url, you have two options to choose from:

1. Just delete the plugin and you'll be let back in. Of course I want you to use it but if it's necessary, it's necessary.

2. Look in your database. This is a little bit more confusing but it's easy to find here. Look for a table named `wp_options`. From there, look for an option named (where 'option_name' is equals to) 'ld_login_base'. That is your login base.

If that confuses you, try running this query:
<code>SELECT * FROM `wp_options` WHERE `option_name` = 'ld_login_base'</code> You will see a column named `meta_value`. That will contain your login URL.

-------------------

The design of the program is to hide the login base so by making it hard to find, I'm just doing my job. :)