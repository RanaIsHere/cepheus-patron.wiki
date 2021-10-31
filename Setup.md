# Cepheus Patron Documentation

Cepheus Patron is a tool to manage a store or a market used specifically for private members. Please keep in mind, however, that this tool is entirely fictional and I do not recommend using it for real life purposes. It is used as of today, specifically school projects. This documentation will be especially used for features that will have to be explained.

You can view this documentation through the website by viewing the footer within the application. There is a button titled Documentation on the bottom right of the footer.

# Features

1. [Admin](https://github.com/RanaIsHere/cepheus-patron/wiki/Admin) =>
   * Register User
   * Report Printout
2. [EDP](https://github.com/RanaIsHere/cepheus-patron/wiki/EDP) =>
   * Register Patrons (members)
   * Adding Products
   * Adding Items from specific Products
   * Register Suppliers
3. [Operator](https://github.com/RanaIsHere/cepheus-patron/wiki/Operator) =>
   * Report Printout
   * Transaction by purchasing items
   * Transaction by buying supplies

# Installation

This project can be installed easily with a few prerequisites:
   * PHP >= 8.0
   * Composer >= 2.0

You can acquire this project by cloning the repository from Github, or by your choice of CLI:
Since I am much more familiar with HTTPS cloning, I will show it down here:
Make sure that you are on the right folder by navigating with `cd`

```
   git clone https://github.com/RanaIsHere/cepheus-patron.git
```

Upon successfully cloning, navigate to the cepheus-patron project folder and do this:
This will automatically recheck over the prerequisites within composer.json.

```
   composer update
```

Once done, you will have a Laravel project not yet capable of running, although has been installed with the prerequisites. To fully install it, you will need to copy the .env_example and generate an APP_KEY. Thankfully, this can be done with two lines of command.

Run these commands separately.

```
   cp .env.example .env

   php artisan key:generate
```

If needed, you will have to edit the .env files according to your needs. Otherwise, no further changes will be needed to the config files.

But wait! There are still few things you need to do, and know later on.
Check the databases section underneath for an addition of this installation section!
Otherwise, you can run the web application by doing this command:

Keep in mind that you do not need to do this, if you use Valet.

```
   php artisan serve
```

# Databases

Keep in mind that the database use MySQL.

Before continuing, you need to create a database with the same name value in your .env file, as an example here:

```php
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=cepheus_patron
   DB_USERNAME=root
   DB_PASSWORD=
```

Through your favorite tool, create a database with the same value of DB_DATABASE.

Due to an existing Seeder within the project, and the tables within the database is generated through Laravel migration tables. It is required for the user to do this:

```php artisan migrate:fresh --seed```

Otherwise all features will not be accessible, and the website will break.

# Login Interface

Due to the project integrating authentication as per the requirement of the project, the user needs to login to a specific account under the privilege of an admin. This user will be required to create an account to their needs from all three privileges upon entering the Admin Account and going to their profile to register an user.

Upon creating an account, the user has to log out of their current account and log into the account that they created with the specific privileges they needed. By default, an admin account is available:

```rust
   Email Address : team_origin@protonmail.com
   Password: admin
```

If you cannot login with this account, please recheck your database and tables. Please look at the section above for further information.

Fortunately, you can change the default admin account and even change its privilege.
And even fortunately, you can check your favorite database manager tool to spy on which account you need for the specific privilege, so you do not need to create accounts by yourself, if you wish to. 

All passwords of these accounts is 'admin' to make things simpler. You are welcome to change them in the factories folder within the database folder by a file named, `UserFactory.php` that utilizes Faker.

```php
   public function definition()
   {
      return [
         'name' => $this->faker->name(),
         'email' => $this->faker->unique()->freeEmail(),
         'email_verified_at' => now(),
         'password' => Hash::make('admin'),
         'level' => $this->faker->randomElement(['ADMIN', 'OPERATOR', 'EDP']),
         'isDeletion' => 0,
         'remember_token' => Str::random(10),
      ];
   }
```

Within the project folder, go to the database folder and proceed to seeders folder. Within the folder is a file named `DatabaseSeeder.php`, edit it:

```php
DB::table('users')->insert([
   'name' => 'admin',
   'email' => 'admin@admin.com',
   'password' => Hash::make('admin'),
   'level' => 'ADMIN'
]);
```

Upon finishing, you must migrate the database once again by doing this:

```php artisan migrate:fresh --seed```

Feel free to try the login authentication once this is done.

# Account Deletion

If you wish to delete an account, please go to the settings under the profile icon. In the middle will be a form where you must insert your password in order to delete your own account. From there, a request will be sent and an admin must accept or decline your request.

Login into your admin account and go to the register user page, scrolling down onto the table to see the account requesting deletion. Accepting will delete the account of all traces while declining will return the account back to its normal state.