Sometime you need to do a nasty thing: overriding logo or image made public by some packages. Or imagine you need to have the most updated version of your beloved library without breaking existing links. How do yo do that?

Easy! These are what you're going to do:

1. Goto your `app-dir`
2. Find out what to extend by:
   - checking directly the package source or
   - starting CUK with `DEBUG=cuk*` flag. This way, a detailed boot process will be shown in front of you.
3. Supposedly this is what you want to extend:
   ```
   /assets/pkgid/jquery
   ```
4. And you want to replace it with your own, more updated one without changing anything, located in:
   ```
   ./lib/jquery-3.x/dist
   ```
5. Create this folder first if it doesn't exist yet:
   ```
   $ mkdir -p ./cuks/pkgid/extend/static
   ```
6. Goto above directory and create `resource.json` file
7. Put this as its content:
   ```js
   {
     "/pkgid/jquery": "adir:/lib/jquery-3.x/dist"
   }
   ```
8. Save the file, restart CUK, and you're done!
