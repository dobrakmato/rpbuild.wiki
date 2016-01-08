Plugin repositories are simply web services that hosts plugin JAR files. 

## Central repository

This is default repository for rpbuild, here are all official plugins published.

You can include it to your build with following lines correctly placed ([repositories](https://github.com/dobrakmato/rpbuild/wiki/Configuration#repositories)):

```
central {
   url: "https://matejkormuth.eu/rpbuild/repo/"
}
```

## Custom repositories

You can declare custom repositories with the following pattern:

```
repository-id {
   url: "https://url.com/to/repo/root/"
}
```

Be careful when adding plugin repositories from untrusted sources, they can contain dangerous code.

## How to setup custom repository?

To be added soon.

------------

Proceed by reading about writing [custom plugins]().