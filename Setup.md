# Cepheus Patron Documentation

Cepheus Patron is a tool to manage a store or a market used specifically for private members. Please keep in mind, however, that this tool is entirely fictional and I do not recommend using it for real life purposes. It is used as of today, specifically school projects. This documentation will be especially used for features that will have to be explained.

# Features

1. Admin =>
   * Register User
   * Report Printout
2. EDP =>
   * Register Patrons (members)
   * Adding Products
   * Adding Items from specific Products
   * Register Suppliers
3. Operator =>
   * Report Printout
   * Transaction by purchasing items
   * Transaction by buying supplies

# Databases

Keep in mind that the database use MySQL.
Due to an existing Seeder within the project, and the database is generated through Laravel migration tables. It is required for the user to do this:

`php artisan migrate:fresh --seed`

Otherwise all features will not be accessible, and the website will break.

# Login Interface

Due to the project integrating authentication as per the requirement of the project, the user needs to login to a specific account under the privilege of an admin. This user will be required to create an account to their needs from all three privileges upon entering the Admin Account and going to their profile to register an user.

Upon creating an account, the user has to log out of their current account and log into the account that they created with the specific privileges they needed.

Fortunately, you can change the default admin account and even change its privilege by doing this:

Within the project folder, go to the database folder and proceed to seeders folder. Within the folder is a file named 'DatabaseSeeder.php', edit it:

```
DB::table('users')->insert([
            'name' => 'admin',
            'email' => 'admin@admin.com',
            'password' => Hash::make('admin'),
            'level' => 'ADMIN'
]);
```

Upon finishing, you must migrate the database once again by doing this:

`php artisan migrate:fresh --seed`

Feel free to try the login authentication once this is done.

# Account Deletion

If you wish to delete an account, please go to the settings under the profile icon. In the middle will be a form where you must insert your password in order to delete your own account. From there, a request will be sent and an admin must accept or decline your request.

Login into your admin account and go to the register user page, scrolling down onto the table to see the account requesting deletion. Accepting will delete the account of all traces while declining will return the account back to its normal state.