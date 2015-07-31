###Welcome to the `Authorization-Security` wiki!

1. What is Authorization Security?
   
     The main target of Authorization Security is to maintain your authorization using annotations or stand alone class. The idea behind it is to make your code more readable and let your domain logic, do what its supposed to do, without taking care of security concerns.


     * @AuthorizationSecurity(type="standard", userFactory="roleUserFactory")
     * @AuthorizationExpression(" user.hasRole('moderator') ")    
    public function editProfile()
    {
       //logic;
    }

2. What is not Authorization Security?

   Authorization Security doesn't provide permissions way to create and manage permissions for your users and resources. What it does provide is a way to integrate your own permissions with the library to check, if user has enough permissions in docblocks and by stand alone class.

3. What's more?

   Authorization Security is extendable in almost any place you would it to be. Have you created your own permissions for system or maybe you're using symfony security? That's not a problem, everyone will be able to use this library.

4. What is advantage over other libraries?

   1. Other libraries provides solution for specific problem (for example only for Symfony Security).
   2. Most libraries doesn't provide dynamic authorization checking. For example SQL to an database, to ask, if user has enough permissions.
   3. Security as annotations.
   4. Multiple ways to extend the library for your needs.
