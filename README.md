# gulp-deploy-ftp

[![Build Status](https://travis-ci.org/fatelei/gulp-deploy-ftp.svg?branch=master)](https://travis-ci.org/fatelei/gulp-deploy-ftp)

Upload file through ftp

## Install

```Shell
npm install --save-dev gulp-deploy-ftp
```

## Usage

```JavaScript
const gulp = require('gulp');
const gulpDeployFtp = require('gulp-deploy-ftp');

gulp.src('path/to/file')
  .pipe(gulpDeployFtp('/tmp', 'localhost', 21, 'foo', 'bar'))
  .pipe(gulp.dest('dest'));
```
