Provides a common value against which paths can be tested to determine if the path has been set, or remains unset. The primary functionality is:

- IsUnsetPathValue(string path): bool, which allows determining if a given path has been set or remains unset. If the given path value is equal to the current unset path value, then the path is unset. Otherwise, the path has been set.

Other functionality includes:

- Default value (null)
- Override capability to use a different value as the current unset path value (for example, String.Empty).
- Reset capability that resets the current unset path value back to the default value.