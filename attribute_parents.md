```perl
 # Hash of parents accessible via their UUID
 my $this_parent = $artifact->{parents}->{$uuid};
```

This is a single parent accessed via its `UUID`.

```json
{
  "action" : {
    "plugin" : "environment:plugins:alignment",
    "output-name" : "alignment",
    "action" : "mafft",
    "inputs" : [
      {
        "sequences" : "602944e2-b5f9-4fc3-a18c-afb5d6eb8646"
      }
    ],
    "type" : "method",
    "parameters" : [
      {
        "n_threads" : 1
      },
      {
        "parttree" : ""
      }
    ],
    "citations" : [
      "action|alignment:2019.10.0|method:mafft|0"
    ]
  },
  "from" : [
    "602944e2-b5f9-4fc3-a18c-afb5d6eb8646"
  ],
  "metadata" : {
    "format" : "AlignedDNASequencesDirectoryFormat",
    "uuid" : "8971016a-7bb5-4a85-994a-8bc248d1bfd3",
    "type" : "FeatureData[AlignedSequence]"
  }
}

```