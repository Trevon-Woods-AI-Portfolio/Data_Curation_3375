# Source checksum verification

Calculated SHA-256 hashes were compared with the values in two independently published source references. Both match. A UCI-issued checksum was not located.

## adult.data
- Calculated: `5b00264637dbfec36bdeaab5676b0b309ff9eb788d63554ca0a249491c86603d`
- Reference: `5b00264637dbfec36bdeaab5676b0b309ff9eb788d63554ca0a249491c86603d`
- Result: MATCH

## adult.test
- Calculated: `a2a9044bc167a35b2361efbabec64e89d69ce82d9790d2980119aac5fd7e9c05`
- Reference: `a2a9044bc167a35b2361efbabec64e89d69ce82d9790d2980119aac5fd7e9c05`
- Result: MATCH

## References
- https://pkg.go.dev/github.com/gomlx/gomlx/examples/adult
- https://huggingface.co/datasets/wwbrannon/ml-interview-examples-adult/blob/main/meta.json
- Additional test-file reference: https://cos.googlesource.com/third_party/kubernetes/%2B/5eb7087ccba0ec82d9ac3409dda3ad3cdb9f688d/test/images/node-perf/pytorch-wide-deep/Dockerfile
