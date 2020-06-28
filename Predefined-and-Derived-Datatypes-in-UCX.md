## What is this page about?

This page contains the current status of the proposal for API changes required for predefined and user-defined (derived) datatypes in UCX.

### Predefined Datatypes

UCX current has the following datatypes defined:

* UCP_DATATYPE_CONTIG
* UCP_DATATYPE_STRIDED  (unclear how this is defined)
* UCP_DATATYPE_IOV
* UCP_DATATYPE_GENERIC

This part of the proposal adds the following additional datatypes (each UCX type corresponds to its natural C type counterpart):

* UCP_DATATYPE_CHAR
* UCP_DATATYPE_UNSIGNED_CHAR
* UCP_DATATYPE_WCHAR_T
* UCP_DATATYPE_INT
* UCP_DATATYPE_UNSIGNED
* UCP_DATATYPE_SHORT
* UCP_DATATYPE_UNSIGNED_SHORT
* UCP_DATATYPE_LONG
* UCP_DATATYPE_UNSIGNED_LONG
* UCP_DATATYPE_LONG_LONG
* UCP_DATATYPE_UNSIGNED_LONG_LONG
* UCP_DATATYPE_INT8_T
* UCP_DATATYPE_INT16_T
* UCP_DATATYPE_INT32_T
* UCP_DATATYPE_INT64_T
* UCP_DATATYPE_UINT8_T
* UCP_DATATYPE_UINT16_T
* UCP_DATATYPE_UINT32_T
* UCP_DATATYPE_UINT64_T
* UCP_DATATYPE_FLOAT
* UCP_DATATYPE_DOUBLE
* UCP_DATATYPE_LONG_DOUBLE
* UCP_DATATYPE_BYTE (will deprecate UCP_DATATYPE_CONTIG)

Additionally the following pair types are defined:

* UCP_DATATYPE_C_COMPLEX
* UCP_DATATYPE_C_DOUBLE_COMPLEX
* UCP_DATATYPE_C_LONG_DOUBLE_COMPLEX
* UCP_DATATYPE_FLOAT_INT
* UCP_DATATYPE_DOUBLE_INT
* UCP_DATATYPE_LONG_DOUBLE_INT
* UCP_DATATYPE_SHORT_INT
* UCP_DATATYPE_2INT
* UCP_DATATYPE_LONG_INT

The following optional types are defined, which would only be available when the compiler supports them:

* UCP_DATATYPE_BFLOAT16
* UCP_DATATYPE__FLOAT16
* UCP_DATATYPE___FLOAT128


### User-defined datatypes

This part of the proposal adds the following new routines for creating user-defined datatypes.

```
int ucp_type_create_dup(ucp_datatype_t oldtype, ucp_datatype_t *newtype);

int ucp_type_create_contig(int count, ucp_datatype_t oldtype, ucp_datatype_t *newtype);

int ucp_type_create_vector(int count, int blocklength, int stride, ucp_datatype_t oldtype,
                           ucp_datatype_t *newtype);

int ucp_type_create_hvector(int count, int blocklength, intptr_t stride, ucp_datatype_t oldtype,
                            ucp_datatype_t *newtype);

int ucp_type_create_indexed_block(int count, int blocklength, const int *array_of_displs,
                                  ucp_datatype_t oldtype, ucp_datatype_t *newtype);

int ucp_type_create_hindexed_block(int count, int blocklength, const intptr_t *array_of_displs,
                                   ucp_datatype_t oldtype, ucp_datatype_t *newtype);

int ucp_type_create_indexed(int count, const int *array_of_blocklengths, const int *array_of_displs,
                            ucp_datatype_t oldtype, ucp_datatype_t *newtype);

int ucp_type_create_hindexed(int count, const int *array_of_blocklengths, const intptr_t *array_of_displs,
                             ucp_datatype_t oldtype, ucp_datatype_t *newtype);

int ucp_type_create_struct(int count, const int *array_of_blocklengths, const intptr_t *array_of_displs,
                           ucp_datatype_t *array_of_types, ucp_datatype_t *newtype);

int ucp_type_create_resized(ucp_datatype_t oldtype, intptr_t lb, uintptr_t extent, ucp_datatype_t *newtype);

int ucp_type_create_subarray(int ndims, const int *array_of_sizes, const int *array_of_subsizes,
                             const int *array_of_starts, ucp_subarray_order_e order, ucp_datatype_t oldtype,
                             ucp_datatype_t *newtype);

int ucp_type_free(ucp_datatype_t type);
```

The following utility functions would also be added:

```
int ucp_type_get_size(ucp_datatype_t type, uintptr_t * size);

int ucp_type_get_true_extent(ucp_datatype_t type, intptr_t * lb, uintptr_t * extent);

int ucp_type_get_extent(ucp_datatype_t type, intptr_t * lb, uintptr_t * extent);
```