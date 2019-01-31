**CPU_Dense**:	CPU backend dense matrix or vector of type **double**.

**CPU_Dense_f**:	CPU backend dense matrix or vector of type **float**.

**CPU_Sparse**:	CPU backend sparse CSR matrix of type **double**.

**CPU_Sparse_f**: CPU backend sparse CSR matrix of type **float**.

**GPU_Dense**:	GPU backend dense matrix or vector of type **double**.

**GPU_Dense_f**:	GPU backend dense matrix or vector of type **float**.

**GPU_Sparse**:	GPU backend sparse CSR matrix of type **double**.

**GPU_Sparse_f**: GPU backend sparse CSR matrix of type **float**.

## Class description

#### CPU_Dense

* **(D) Values**:	Host vector of length Size[2] storing type double.
* **(D) Size**:		Array containing [ m, n, n*m ]
* **(D) isVector**: Zero if it is not a Vector and One if it is a Vector.
* **add**:			Links to CPU_methods.dadd().
* **madd**:			Links to CPU_methods.dadd().
* **trans**:		Transposes the Matrix or Vector.
* **scp**:			Links to CPU_methods.dscp().
* **dot**:			Links to CPU_methods.ddot().
* **mv**:			Links to CPU_methods.ddgemv().
* **mm**:			Links to CPU_methods.ddgemm().
* **clone**: 		Make a clone.
* **conv**:  		Convert the backend type

#### CPU_Dense_f

* **(D) Values**:	Host vector of length Size[2] storing type float.
* **(D) Size**:		Array containing [ m, n, n*m ]
* **(D) isVector**: Zero if it is not a Vector and One if it is a Vector.
* **add**:			Links to CPU_methods.fadd().
* **madd**:			Links to CPU_methods.fadd().
* **trans**:		Transposes the Matrix or Vector.
* **scp**:			Links to CPU_methods.fscp().
* **dot**:			Links to CPU_methods.fdot().
* **mv**:			Links to CPU_methods.dfgemv().
* **mm**:			Links to CPU_methods.dfgemm().
* **clone**: 		Make a clone.
* **conv**:  		Convert the backend type

#### GPU_Dense

* **(D) handles**: Handles to CUDA libraries.
* **(D) Values**:	Device vector of length Size[2] storing type double.
* **(D) Size**:		Array containing [ m, n, n*m ]
* **(D) isVector**: Zero if it is not a Vector and One if it is a Vector.
* **add**:			Links to GPU_methods.dadd().
* **madd**:			Links to GPU_methods.dadd().
* **trans**:		Transposes the Matrix or Vector.
* **scp**:			Links to GPU_methods.dscp().
* **dot**:			Links to GPU_methods.ddot().
* **mv**:			Links to GPU_methods.ddgemv().
* **mm**:			Links to GPU_methods.ddgemm().
* **clone**: 		Make a clone.
* **conv**:  		Convert the backend type

#### GPU_Dense_f

* **(D) handles**: Handles to CUDA libraries.
* **(D) Values**:	Device vector of length Size[2] storing type float.
* **(D) Size**:		Array containing [ m, n, n*m ]
* **(D) isVector**: Zero if it is not a Vector and One if it is a Vector.
* **add**:			Links to GPU_methods.fadd().
* **madd**:			Links to GPU_methods.fadd().
* **trans**:		Transposes the Matrix or Vector.
* **scp**:			Links to GPU_methods.fscp().
* **dot**:			Links to GPU_methods.fdot().
* **mv**:			Links to GPU_methods.dfgemv().
* **mm**:			Links to GPU_methods.dfgemm().
* **clone**: 		Make a clone.
* **conv**:  		Convert the backend type

#### CPU_Sparse

* **(D) Values**:	Host vector of length Size[2] storing type double.
* **(D) Size**:		Array containing [ m, n, nnz ]
* **(D) Ib**:		Host vector of length Size[0] storing pointer list type int.
* **(D) Ie**:		Host vector of length Size[0] storing pointer list type int.
* **(D) J**:		Host vector of length Size[2] storing type int.
* **add**:			Links to CPU_methods.dadd().
* **madd**:			Links to CPU_methods.spdadd().
* **trans**:		Transposes the Matrix.
* **scp**:			Links to CPU_methods.dscp().
* **mv**:			Links to CPU_methods.spdgemv().
* **mm**:			Links to CPU_methods.spdgemm().
* **clone**: 		Make a clone.
* **conv**:  		Convert the backend type

#### CPU_Sparse_f

* **(D) Values**:	Host vector of length Size[2] storing type float.
* **(D) Size**:		Array containing [ m, n, nnz ]
* **(D) Ib**:		Host vector of length Size[0] storing pointer list type int.
* **(D) Ie**:		Host vector of length Size[0] storing pointer list type int.
* **add**:			Links to CPU_methods.fadd().
* **madd**:			Links to CPU_methods.spfadd().
* **trans**:		Transposes the Matrix.
* **scp**:			Links to CPU_methods.fscp().
* **mv**:			Links to CPU_methods.spfgemv().
* **mm**:			Links to CPU_methods.spfgemm().
* **clone**: 		Make a clone.
* **conv**:  		Convert the backend type

#### GPU_Sparse

* **(D) handles**: Handles to CUDA libraries.
* **(D) descr**: Matrix description required for cuSPARSE.
* **(D) Values**:	Device vector of length Size[2] storing type double.
* **(D) Size**:		Array containing [ m, n, nnz ]
* **(D) I**:		Device vector of length Size[0] + 1 storing pointer list type int.
* **(D) J**:		Device vector of length Size[2] storing type int.
* **add**:			Links to GPU_methods.dadd().
* **madd**:			Links to GPU_methods.spdadd().
* **trans**:		Transposes the Matrix.
* **scp**:			Links to GPU_methods.dscp().
* **mv**:			Links to GPU_methods.spdgemv().
* **mm**:			Links to GPU_methods.spdgemm().
* **clone**: 		Make a clone.
* **conv**:  		Convert the backend type

#### GPU_Sparse_f

* **(D) handles**: Handles to CUDA libraries.
* **(D) descr**: Matrix description required for cuSPARSE.
* **(D) Values**:	Device vector of length Size[2] storing type float.
* **(D) Size**:		Array containing [ m, n, nnz ]
* **(D) I**:		Device vector of length Size[0] + 1 storing pointer list type int.
* **(D) J**:		Device vector of length Size[2] storing type int.
* **add**:			Links to GPU_methods.fadd().
* **madd**:			Links to GPU_methods.spdadd().
* **trans**:		Transposes the Matrix.
* **scp**:			Links to GPU_methods.fscp().
* **mv**:			Links to GPU_methods.spfgemv().
* **mm**:			Links to GPU_methods.spfgemm().
* **clone**: 		Make a clone.
* **conv**:  		Convert the backend type