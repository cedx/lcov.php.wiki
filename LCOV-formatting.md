# Format coverage data to the LCOV format
Each class provided by this library has a dedicated `__toString()` instance method returning the corresponding data formatted as [LCOV](http://ltp.sourceforge.net/coverage/lcov.php) string.
All you have to do is to create the adequate structure using these different classes, and to export the final result:

```php
use Lcov\{FunctionCoverage, LineCoverage, LineData, Report, SourceFile};

$sourceFile = new SourceFile(
  path: "/home/cedx/lcov.php/fixture.php",
  functions: new FunctionCoverage(found: 1, hit: 1),
  lines: new LineCoverage(found: 2, hit: 2, data: [
    new LineData(lineNumber: 6, executionCount: 2, checksum: "PF4Rz2r7RTliO9u6bZ7h6g"),
    new LineData(lineNumber: 7, executionCount: 2, checksum: "yGMB6FhEEAd8OyASe3Ni1w")
  ])
);

$report = new Report("Example", [$sourceFile]);
print $report;
```

The `Report->__toString()` method will return a [LCOV](http://ltp.sourceforge.net/coverage/lcov.php) report formatted like this:

```
TN:Example
SF:/home/cedx/lcov.php/fixture.php
FNF:1
FNH:1
DA:6,2,PF4Rz2r7RTliO9u6bZ7h6g
DA:7,2,yGMB6FhEEAd8OyASe3Ni1w
LF:2
LH:2
end_of_record
```

> See the [API reference](https://cedx.github.io/lcov.php) of this library for detailed information on the available classes.