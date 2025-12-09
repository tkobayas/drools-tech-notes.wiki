(Mark)
So I am writing down how to deal with the issue of say Vehicle.drive() and Car.drive(). I realised that if the code compiled, which we know it did to get this far, then it must be using a method common to both.
1. Hash the method body independently.
2. If body hashes collide, check if equal.
3. If bodies are equal, then check if the number of parameters is the same, and for each parameter, check if one is an instance of the other, or the other way around. As long as this holds for all parameters, they can be shared.
4. However the used method signature might need to change, to ensure each Parameter uses the base class. Otherwise, it might have a problem being called.

for 4. we know this is OK, because it all compiled ok already against the base class. And the child class can be called on a parameter that specifies the base class, but not the other way around.