<h2>Pull from CocoaPods</h2>

`pod 'PROJ', '~> 9.4.0'`

<h3>Module Headers</h3>

If you use `use_modular_headers!` in your Podfile, you may need to disable modular headers for PROJ.

`pod 'PROJ', '~> 9.4.0', :modular_headers => false`

Or when the dependency is inherited from another Pod:

`pod 'PROJ', :modular_headers => false`

<h2>Xcode Setup</h2>

Add `libc++.tbd` and `libsqlite3.tbd` to project target `Frameworks and Libraries`

**Note**: When using PROJ through another library such as [proj-ios](https://github.com/ngageoint/projections-ios), the files [should be included already](https://github.com/ngageoint/projections-ios/blob/9d2d0aeff2f89304b693bc1fd8423ad4105097d3/proj-ios.podspec#L22).

![Xcode](https://github.com/ngageoint/PROJ/assets/11667761/24f52ef5-3589-4979-87aa-ec26351972e5)

<h2>Database</h2>

PROJ [proj.db](https://proj.org/en/9.4/resource_files.html#proj-db) - [search paths](https://proj.org/en/9.4/faq.html#why-am-i-getting-the-error-cannot-find-proj-db)

[Set](https://github.com/ngageoint/projections-ios/blob/9d2d0aeff2f89304b693bc1fd8423ad4105097d3/proj-ios/PROJProjectionFactory.m#L41) the PROJ [database path](https://github.com/ngageoint/projections-ios/blob/9d2d0aeff2f89304b693bc1fd8423ad4105097d3/proj-ios/PROJIOUtils.m#L18)

```
NSString *databasePath = [PROJIOUtils databasePath];
proj_context_set_database_path(PJ_DEFAULT_CTX, [databasePath UTF8String], NULL, NULL);
```

~~[Copy Database](https://github.com/ngageoint/projections-ios/blob/2ebc88ec9f600cb77d2c44323f060494014863e5/proj-ios/PROJIOUtils.m#L42) from `PROJ` Pod (`Pods/PROJ/proj.db`) to Current Directory~~

<h2>Import</h2>

`#import "proj.h"`

<h2>Documentation</h2>

[Quick start](https://proj.org/en/9.4/development/quickstart.html)

[Functions](https://proj.org/en/9.4/development/reference/functions.html)

<h2>Example</h2>

[projections-ios](https://github.com/ngageoint/projections-ios/tree/PROJ) library
