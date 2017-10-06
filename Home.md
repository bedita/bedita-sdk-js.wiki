Welcome to the bedita-sdk-js wiki!

bedita-sdk-js provides a basic development kit in javascript for bedita4 developer.
You can find main `collections`, `factories` and `models` objects in the corresponding `src` folders.

# Install

`npm install bedita-sdk-js`

# Publish on npm

1. Edit `package.json` and set a new version, i.e.: `"version": "4.0.0-alpha.10",`
2. Create and push tag:
```
$ git tag v4.0.0-alpha.10
$ git push origin v4.0.0-alpha.10
Total 0 (delta 0), reused 0 (delta 0)
To github.com:bedita/bedita-sdk-js.git
 * [new tag]         v4.0.0-alpha.10 -> v4.0.0-alpha.10
```
3. npm login:
```
$ npm adduser
Username: bedita
Password: 
Email: (this IS public) info@bedita.com
Logged in as bedita on https://registry.npmjs.org/.
```
4. npm publish:
```
$ npm publish --access public
+ bedita-sdk-js@4.0.0-alpha.10
```