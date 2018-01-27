### How to perform migration
0. Ensure you have VS 2015 or higher with .NET 4.5 onboard.
1. Upgrade NUnit v2 up to 2.6.4 in your unit test projects.
2. Install the nuget https://www.nuget.org/packages/NUnit.Migrator in your unit test projects.
3. Compile and see errors/warnings that begin with NU2M- prefix.
4. Each one has a squiggle with a light bulb - apply the code fix (examine the option for the entire solution).
5. Repeat the procedure until no automatic fix is left. 
6. Solve the rest (non-fixed) manually.
7. Upgrade NUnit to V3.
8. Compile and run unit tests.
9. Remove the nuget from unit test projects.

### Examples

#####  Expected exceptions

[[https://github.com/wachulski/nunit-migrator/blob/master/img/howto_anim_exceptions.gif|Migrating expected exceptions]]