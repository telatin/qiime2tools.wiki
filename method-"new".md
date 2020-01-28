# Create an artifact object

The `new()` method only allows to import an artifact from file:

```perl
use Qiime2::Artifact;
 
my $artifact = Qiime2::Artifact->new( {
      filename => 'tree.qza'
  } );
 
print "Artifact_ID: ",  $artifact->{id};
```

The artifact object (`$artifact`) has a work-in-progress API, that is first defined in this wiki, then implemented as a unit test, and finally coded in the module.