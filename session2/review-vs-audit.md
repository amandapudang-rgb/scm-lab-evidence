# Code review versus formal configuration audit

A code review is a peer check of one proposed change, done continuously during development. In my pull request #2, I reviewed the traceability note template before merging and found a formatting problem (an extra backslash in the heading), which was fixed in a new commit before the merge.

A formal configuration audit is a planned and independent check, usually done before a release or baseline. The Functional Configuration Audit (FCA) checks that the product does what its requirements specify, and the Physical Configuration Audit (PCA) checks that what was built matches its documentation. So a review looks at one change at a time, while an audit checks the whole product against its requirements and documents.
