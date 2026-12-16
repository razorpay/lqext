[![Build Status](https://travis-ci.org/jitendra-1217/lqext.svg?branch=master)](https://travis-ci.org/jitendra-1217/lqext)

# lqext

## What
Makes Laravel's dispatchers which are buses, events & mailable, transaction  
aware. I.e. dispatching events, jobs or mailable, be it queued or sync in  
complex flows, inside nested transaction etc will work as normal expectation.  

## How
Thanks to framework's design which allows extending any service of its easily  
and within limits.  

The library extends a very few methods of events, mailer and dispatcher  
services of framework. The extending is done via decoration  
pattern instead of sub-classing.  

## Use
Install using composer  
```bash
composer require jitendra/lqext
```

Copy configuration  
```bash
cp vendor/jitendra/lqext/src/config.php config/lqext.php
```

### Transaction aware dispatching
Besides whitelisting dispatch-able names in above config file, we can use below  
trait in any of job, mailable classes.  
```php
class Job
{
    use \Jitendra\Lqext\TransactionAware;

    // ...
}
```
