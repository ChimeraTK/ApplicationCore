# CR-002: Remove DummyRegisterRawAccessor from the test fixture

Synopsis: Refactoring: Replace `ChimeraTK::DummyRegisterRawAccessor` in the
shared test fixture `FixtureWithPollAndPushInput` by the non-raw
`ChimeraTK::DummyRegisterAccessor`. `DummyRegisterRawAccessor` is now a class
template requiring an explicit element type, so dropping it also removes the
raw dummy backdoor and that explicit argument.

Status: IMPLEMENTATION REVIEWED

## Requirements

- `tests/include/fixtures.h` uses no `ChimeraTK::DummyRegisterRawAccessor`
  and no `DeviceBackend::getRawAccessor()`.
- The four `FixtureWithPollAndPushInput` members
  `exceptionDummyRegister`, `exceptionDummyRegister2`,
  `exceptionDummyRegister3` and `exceptionDummy2Register` become
  `ChimeraTK::DummyRegisterAccessor<int>`.
- Registers stay the same: device 1 `REG1`, `REG2`, `REG3`, device 2 `REG1`.
- Register access stays a direct memory access, unaffected by the simulated
  exceptions (`throwExceptionOpen`, `throwExceptionRead`,
  `throwExceptionWrite`) and by the read-only flag of `REG1`, with the
  backend's storage lock held around each access.
- Values, map files and test behaviour stay unchanged.

## Specifications

- Affected: `tests/include/fixtures.h`,
  `tests/executables_src/testExceptionHandling.cc`.
- Fixture members are constructed from `deviceBackend.get()` and
  `deviceBackend2.get()` with module `""` and the register name. The non-raw
  accessors hold non-owning pointers, so `deviceBackend` and `deviceBackend2`
  must stay declared before the four members.
- Register names are `REG1`, `REG2`, `REG3`; the `DUMMY_WRITEABLE` alias is
  not needed, as the non-raw accessor ignores the read-only flag and writes
  the register memory directly.
- In `FixtureWithPollAndPushInput` (`tests/include/fixtures.h`), the unused
  `read<T>` helpers (both overloads) and the rvalue `write` overloads are
  removed. The remaining `write` helper is a non-template taking
  `ChimeraTK::DummyRegisterAccessor<int>&` and `int`, keeps its name and call
  sites, holds `getBufferLock()` and assigns `value`.
- The `write` helper and every direct read of the four members in
  `testExceptionHandling.cc` hold the lock from `getBufferLock()` around the
  access. This includes the `operator[]` reads and the `int` conversion of a
  member at the assertions in B_2_3_5, B_3_2_3 and B_4_1.
- The raw accessor skips the fixed-point conversion of the non-raw accessor.
  All four registers are 32 bit with 0 fractional bits in the map, so that
  conversion is the identity and the integer test values remain valid.

### Alternatives considered

- Device-catalogue accessors (with the `REG1.DUMMY_WRITEABLE` suffix) for
  the write members and non-raw accessors for the read members: the read
  members cannot use the device catalogue, because B_3_2_3 checks the
  register content while `throwExceptionRead` is set and such a read throws.
  Mixing the two accessor kinds in one fixture gives no benefit.
- Explicit template argument for the raw accessor
  (`DummyRegisterRawAccessor<int32_t>`): keeps the raw backdoor and its
  skipped conversion, which the fixture does not need.

## Test plan

- `tests/executables_src/testExceptionHandling.cc` (modified): builds and
  passes with the added lock guards.

## Deferred issue

- DI-1 [ACCEPTED] src/Application.cc Application::shutdown() calls
  getPythonModuleManager().deinit() without the #ifdef
  CHIMERATK_APPLICATION_CORE_WITH_PYTHON guard used for the member and elsewhere
  in the file, so a build without pybind11 fails to compile; outside this change
  and not fixed.
