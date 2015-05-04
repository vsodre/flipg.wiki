# Welcome to the FlipG!

FlipG is the final project of software engineering class at UWGB.

# Requirements for running FlipG

Since FlipG is based on Laravel framework, they have the same [requirements](http://laravel.com/docs/5.0#server-requirements):

* PHP >= 5.4
* Mcrypt PHP Extension
* OpenSSL PHP Extension
* Mbstring PHP Extension
* Tokenizer PHP Extension
* [MongoDB](https://www.mongodb.org/downloads)

If you are running ubuntu, the folowing command line may take care: `$ sudo apt-get install php5 php5-mcrypt mongodb`

# Running FlipG

First of all, you need the codes from FlipG. In order to have them do the following command: `git clone https://github.com/vsodre/flipg`. Once the download is finished, go to FlipG's directory: `cd flipg`. Now, you have 2 different ways to run FlipG: The builtin webserver, **for development only**, or through a webserver, like apache or nginx.
## Builtin webserver
On FlipG's directory type: `php artisan serve`. Then open your web browser on the following address: [http://localhost:8000](http://localhost:8000)