# `password` Submodule <a name="`password` Submodule" id="@cdktn/provider-random.password"></a>

## Constructs <a name="Constructs" id="Constructs"></a>

### Password <a name="Password" id="@cdktn/provider-random.password.Password"></a>

- *Implements:* github.com/aws/constructs-go/constructs/v10.IConstruct, github.com/aws/constructs-go/constructs/v10.IDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformResource, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable, github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformAddressable, github.com/open-constructs/cdk-terrain-go/cdktn.IInterpolatingParent

Represents a {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password | random_password}.

#### Initializers <a name="Initializers" id="@cdktn/provider-random.password.Password.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-random-go/random/v16/password"

password.NewPassword(scope Construct, id *string, config PasswordConfig) Password
```

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-random.password.Password.Initializer.parameter.scope">scope</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Construct</code> | The scope in which to define this construct. |
| <code><a href="#@cdktn/provider-random.password.Password.Initializer.parameter.id">id</a></code> | <code>*string</code> | The scoped construct ID. |
| <code><a href="#@cdktn/provider-random.password.Password.Initializer.parameter.config">config</a></code> | <code><a href="#@cdktn/provider-random.password.PasswordConfig">PasswordConfig</a></code> | *No description.* |

---

##### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-random.password.Password.Initializer.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

##### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-random.password.Password.Initializer.parameter.id"></a>

- *Type:* *string

The scoped construct ID.

Must be unique amongst siblings in the same scope

---

##### `config`<sup>Required</sup> <a name="config" id="@cdktn/provider-random.password.Password.Initializer.parameter.config"></a>

- *Type:* <a href="#@cdktn/provider-random.password.PasswordConfig">PasswordConfig</a>

---

#### Methods <a name="Methods" id="Methods"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-random.password.Password.toString">ToString</a></code> | Returns a string representation of this construct. |
| <code><a href="#@cdktn/provider-random.password.Password.with">With</a></code> | Applies one or more mixins to this construct. |
| <code><a href="#@cdktn/provider-random.password.Password.addOverride">AddOverride</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.overrideLogicalId">OverrideLogicalId</a></code> | Overrides the auto-generated logical ID with a specific ID. |
| <code><a href="#@cdktn/provider-random.password.Password.resetOverrideLogicalId">ResetOverrideLogicalId</a></code> | Resets a previously passed logical Id to use the auto-generated logical id again. |
| <code><a href="#@cdktn/provider-random.password.Password.toHclTerraform">ToHclTerraform</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.toMetadata">ToMetadata</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.toTerraform">ToTerraform</a></code> | Adds this resource to the terraform JSON output. |
| <code><a href="#@cdktn/provider-random.password.Password.addDependsOn">AddDependsOn</a></code> | Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`. |
| <code><a href="#@cdktn/provider-random.password.Password.addMoveTarget">AddMoveTarget</a></code> | Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move. |
| <code><a href="#@cdktn/provider-random.password.Password.getAnyMapAttribute">GetAnyMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.getBooleanAttribute">GetBooleanAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.getBooleanMapAttribute">GetBooleanMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.getListAttribute">GetListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.getNumberAttribute">GetNumberAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.getNumberListAttribute">GetNumberListAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.getNumberMapAttribute">GetNumberMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.getStringAttribute">GetStringAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.getStringMapAttribute">GetStringMapAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.hasResourceMove">HasResourceMove</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.importFrom">ImportFrom</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.instanceFqn">InstanceFqn</a></code> | Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`. |
| <code><a href="#@cdktn/provider-random.password.Password.interpolationForAttribute">InterpolationForAttribute</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.moveFromId">MoveFromId</a></code> | Move the resource corresponding to "id" to this resource. |
| <code><a href="#@cdktn/provider-random.password.Password.moveTo">MoveTo</a></code> | Moves this resource to the target resource given by moveTarget. |
| <code><a href="#@cdktn/provider-random.password.Password.moveToId">MoveToId</a></code> | Moves this resource to the resource corresponding to "id". |
| <code><a href="#@cdktn/provider-random.password.Password.resetKeepers">ResetKeepers</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.resetLower">ResetLower</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.resetMinLower">ResetMinLower</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.resetMinNumeric">ResetMinNumeric</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.resetMinSpecial">ResetMinSpecial</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.resetMinUpper">ResetMinUpper</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.resetNumber">ResetNumber</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.resetNumeric">ResetNumeric</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.resetOverrideSpecial">ResetOverrideSpecial</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.resetSpecial">ResetSpecial</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.resetUpper">ResetUpper</a></code> | *No description.* |

---

##### `ToString` <a name="ToString" id="@cdktn/provider-random.password.Password.toString"></a>

```go
func ToString() *string
```

Returns a string representation of this construct.

##### `With` <a name="With" id="@cdktn/provider-random.password.Password.with"></a>

```go
func With(mixins ...IMixin) IConstruct
```

Applies one or more mixins to this construct.

Mixins are applied in order. The list of constructs is captured at the
start of the call, so constructs added by a mixin will not be visited.
Use multiple `with()` calls if subsequent mixins should apply to added
constructs.

###### `mixins`<sup>Required</sup> <a name="mixins" id="@cdktn/provider-random.password.Password.with.parameter.mixins"></a>

- *Type:* ...github.com/aws/constructs-go/constructs/v10.IMixin

The mixins to apply.

---

##### `AddOverride` <a name="AddOverride" id="@cdktn/provider-random.password.Password.addOverride"></a>

```go
func AddOverride(path *string, value interface{})
```

###### `path`<sup>Required</sup> <a name="path" id="@cdktn/provider-random.password.Password.addOverride.parameter.path"></a>

- *Type:* *string

---

###### `value`<sup>Required</sup> <a name="value" id="@cdktn/provider-random.password.Password.addOverride.parameter.value"></a>

- *Type:* interface{}

---

##### `OverrideLogicalId` <a name="OverrideLogicalId" id="@cdktn/provider-random.password.Password.overrideLogicalId"></a>

```go
func OverrideLogicalId(newLogicalId *string)
```

Overrides the auto-generated logical ID with a specific ID.

###### `newLogicalId`<sup>Required</sup> <a name="newLogicalId" id="@cdktn/provider-random.password.Password.overrideLogicalId.parameter.newLogicalId"></a>

- *Type:* *string

The new logical ID to use for this stack element.

---

##### `ResetOverrideLogicalId` <a name="ResetOverrideLogicalId" id="@cdktn/provider-random.password.Password.resetOverrideLogicalId"></a>

```go
func ResetOverrideLogicalId()
```

Resets a previously passed logical Id to use the auto-generated logical id again.

##### `ToHclTerraform` <a name="ToHclTerraform" id="@cdktn/provider-random.password.Password.toHclTerraform"></a>

```go
func ToHclTerraform() interface{}
```

##### `ToMetadata` <a name="ToMetadata" id="@cdktn/provider-random.password.Password.toMetadata"></a>

```go
func ToMetadata() interface{}
```

##### `ToTerraform` <a name="ToTerraform" id="@cdktn/provider-random.password.Password.toTerraform"></a>

```go
func ToTerraform() interface{}
```

Adds this resource to the terraform JSON output.

##### `AddDependsOn` <a name="AddDependsOn" id="@cdktn/provider-random.password.Password.addDependsOn"></a>

```go
func AddDependsOn(dependency ITerraformDependable)
```

Adds a dependency on another element, rendered in `depends_on` after the existing entries of `dependsOn`.

###### `dependency`<sup>Required</sup> <a name="dependency" id="@cdktn/provider-random.password.Password.addDependsOn.parameter.dependency"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `AddMoveTarget` <a name="AddMoveTarget" id="@cdktn/provider-random.password.Password.addMoveTarget"></a>

```go
func AddMoveTarget(moveTarget *string)
```

Adds a user defined moveTarget string to this resource to be later used in .moveTo(moveTarget) to resolve the location of the move.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-random.password.Password.addMoveTarget.parameter.moveTarget"></a>

- *Type:* *string

The string move target that will correspond to this resource.

---

##### `GetAnyMapAttribute` <a name="GetAnyMapAttribute" id="@cdktn/provider-random.password.Password.getAnyMapAttribute"></a>

```go
func GetAnyMapAttribute(terraformAttribute *string) *map[string]interface{}
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-random.password.Password.getAnyMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanAttribute` <a name="GetBooleanAttribute" id="@cdktn/provider-random.password.Password.getBooleanAttribute"></a>

```go
func GetBooleanAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-random.password.Password.getBooleanAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetBooleanMapAttribute` <a name="GetBooleanMapAttribute" id="@cdktn/provider-random.password.Password.getBooleanMapAttribute"></a>

```go
func GetBooleanMapAttribute(terraformAttribute *string) *map[string]*bool
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-random.password.Password.getBooleanMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetListAttribute` <a name="GetListAttribute" id="@cdktn/provider-random.password.Password.getListAttribute"></a>

```go
func GetListAttribute(terraformAttribute *string) *[]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-random.password.Password.getListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberAttribute` <a name="GetNumberAttribute" id="@cdktn/provider-random.password.Password.getNumberAttribute"></a>

```go
func GetNumberAttribute(terraformAttribute *string) *f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-random.password.Password.getNumberAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberListAttribute` <a name="GetNumberListAttribute" id="@cdktn/provider-random.password.Password.getNumberListAttribute"></a>

```go
func GetNumberListAttribute(terraformAttribute *string) *[]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-random.password.Password.getNumberListAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetNumberMapAttribute` <a name="GetNumberMapAttribute" id="@cdktn/provider-random.password.Password.getNumberMapAttribute"></a>

```go
func GetNumberMapAttribute(terraformAttribute *string) *map[string]*f64
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-random.password.Password.getNumberMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringAttribute` <a name="GetStringAttribute" id="@cdktn/provider-random.password.Password.getStringAttribute"></a>

```go
func GetStringAttribute(terraformAttribute *string) *string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-random.password.Password.getStringAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `GetStringMapAttribute` <a name="GetStringMapAttribute" id="@cdktn/provider-random.password.Password.getStringMapAttribute"></a>

```go
func GetStringMapAttribute(terraformAttribute *string) *map[string]*string
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-random.password.Password.getStringMapAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `HasResourceMove` <a name="HasResourceMove" id="@cdktn/provider-random.password.Password.hasResourceMove"></a>

```go
func HasResourceMove() interface{}
```

##### `ImportFrom` <a name="ImportFrom" id="@cdktn/provider-random.password.Password.importFrom"></a>

```go
func ImportFrom(id *string, provider TerraformProvider)
```

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-random.password.Password.importFrom.parameter.id"></a>

- *Type:* *string

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-random.password.Password.importFrom.parameter.provider"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `InstanceFqn` <a name="InstanceFqn" id="@cdktn/provider-random.password.Password.instanceFqn"></a>

```go
func InstanceFqn(key interface{}) *string
```

Address of one instance of this resource when it was created with `forEach` or `count`, usable wherever an `fqn` is, e.g. to reach an attribute of that instance with `Fn.lookupNested(res.instanceFqn("key"), ["attr"])`, which renders `type.id["key"].attr`. `Fn.lookupNested(res.fqn, ["key", "attr"])` would render `type.id.key.attr`, which Terraform rejects for `for_each`.

###### `key`<sup>Required</sup> <a name="key" id="@cdktn/provider-random.password.Password.instanceFqn.parameter.key"></a>

- *Type:* interface{}

the `for_each` key (string) or `count` index (number);

may be a
token, in which case it renders as `type.id[<expression>]`

---

##### `InterpolationForAttribute` <a name="InterpolationForAttribute" id="@cdktn/provider-random.password.Password.interpolationForAttribute"></a>

```go
func InterpolationForAttribute(terraformAttribute *string) IResolvable
```

###### `terraformAttribute`<sup>Required</sup> <a name="terraformAttribute" id="@cdktn/provider-random.password.Password.interpolationForAttribute.parameter.terraformAttribute"></a>

- *Type:* *string

---

##### `MoveFromId` <a name="MoveFromId" id="@cdktn/provider-random.password.Password.moveFromId"></a>

```go
func MoveFromId(id *string)
```

Move the resource corresponding to "id" to this resource.

Note that the resource being moved from must be marked as moved using its instance function.

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-random.password.Password.moveFromId.parameter.id"></a>

- *Type:* *string

Full id of resource being moved from, e.g. "aws_s3_bucket.example".

---

##### `MoveTo` <a name="MoveTo" id="@cdktn/provider-random.password.Password.moveTo"></a>

```go
func MoveTo(moveTarget *string, index interface{})
```

Moves this resource to the target resource given by moveTarget.

###### `moveTarget`<sup>Required</sup> <a name="moveTarget" id="@cdktn/provider-random.password.Password.moveTo.parameter.moveTarget"></a>

- *Type:* *string

The previously set user defined string set by .addMoveTarget() corresponding to the resource to move to.

---

###### `index`<sup>Optional</sup> <a name="index" id="@cdktn/provider-random.password.Password.moveTo.parameter.index"></a>

- *Type:* interface{}

Optional The index corresponding to the key the resource is to appear in the foreach of a resource to move to.

---

##### `MoveToId` <a name="MoveToId" id="@cdktn/provider-random.password.Password.moveToId"></a>

```go
func MoveToId(id *string)
```

Moves this resource to the resource corresponding to "id".

###### `id`<sup>Required</sup> <a name="id" id="@cdktn/provider-random.password.Password.moveToId.parameter.id"></a>

- *Type:* *string

Full id of resource to move to, e.g. "aws_s3_bucket.example".

---

##### `ResetKeepers` <a name="ResetKeepers" id="@cdktn/provider-random.password.Password.resetKeepers"></a>

```go
func ResetKeepers()
```

##### `ResetLower` <a name="ResetLower" id="@cdktn/provider-random.password.Password.resetLower"></a>

```go
func ResetLower()
```

##### `ResetMinLower` <a name="ResetMinLower" id="@cdktn/provider-random.password.Password.resetMinLower"></a>

```go
func ResetMinLower()
```

##### `ResetMinNumeric` <a name="ResetMinNumeric" id="@cdktn/provider-random.password.Password.resetMinNumeric"></a>

```go
func ResetMinNumeric()
```

##### `ResetMinSpecial` <a name="ResetMinSpecial" id="@cdktn/provider-random.password.Password.resetMinSpecial"></a>

```go
func ResetMinSpecial()
```

##### `ResetMinUpper` <a name="ResetMinUpper" id="@cdktn/provider-random.password.Password.resetMinUpper"></a>

```go
func ResetMinUpper()
```

##### `ResetNumber` <a name="ResetNumber" id="@cdktn/provider-random.password.Password.resetNumber"></a>

```go
func ResetNumber()
```

##### `ResetNumeric` <a name="ResetNumeric" id="@cdktn/provider-random.password.Password.resetNumeric"></a>

```go
func ResetNumeric()
```

##### `ResetOverrideSpecial` <a name="ResetOverrideSpecial" id="@cdktn/provider-random.password.Password.resetOverrideSpecial"></a>

```go
func ResetOverrideSpecial()
```

##### `ResetSpecial` <a name="ResetSpecial" id="@cdktn/provider-random.password.Password.resetSpecial"></a>

```go
func ResetSpecial()
```

##### `ResetUpper` <a name="ResetUpper" id="@cdktn/provider-random.password.Password.resetUpper"></a>

```go
func ResetUpper()
```

#### Static Functions <a name="Static Functions" id="Static Functions"></a>

| **Name** | **Description** |
| --- | --- |
| <code><a href="#@cdktn/provider-random.password.Password.isConstruct">IsConstruct</a></code> | Checks if `x` is a construct. |
| <code><a href="#@cdktn/provider-random.password.Password.isTerraformElement">IsTerraformElement</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.isTerraformResource">IsTerraformResource</a></code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.generateConfigForImport">GenerateConfigForImport</a></code> | Generates CDKTN code for importing a Password resource upon running "cdktn plan <stack-name>". |

---

##### `IsConstruct` <a name="IsConstruct" id="@cdktn/provider-random.password.Password.isConstruct"></a>

```go
import "github.com/cdktn-io/cdktn-provider-random-go/random/v16/password"

password.Password_IsConstruct(x interface{}) *bool
```

Checks if `x` is a construct.

Use this method instead of `instanceof` to properly detect `Construct`
instances, even when the construct library is symlinked.

Explanation: in JavaScript, multiple copies of the `constructs` library on
disk are seen as independent, completely different libraries. As a
consequence, the class `Construct` in each copy of the `constructs` library
is seen as a different class, and an instance of one class will not test as
`instanceof` the other class. `npm install` will not create installations
like this, but users may manually symlink construct libraries together or
use a monorepo tool: in those cases, multiple copies of the `constructs`
library can be accidentally installed, and `instanceof` will behave
unpredictably. It is safest to avoid using `instanceof`, and using
this type-testing method instead.

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-random.password.Password.isConstruct.parameter.x"></a>

- *Type:* interface{}

Any object.

---

##### `IsTerraformElement` <a name="IsTerraformElement" id="@cdktn/provider-random.password.Password.isTerraformElement"></a>

```go
import "github.com/cdktn-io/cdktn-provider-random-go/random/v16/password"

password.Password_IsTerraformElement(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-random.password.Password.isTerraformElement.parameter.x"></a>

- *Type:* interface{}

---

##### `IsTerraformResource` <a name="IsTerraformResource" id="@cdktn/provider-random.password.Password.isTerraformResource"></a>

```go
import "github.com/cdktn-io/cdktn-provider-random-go/random/v16/password"

password.Password_IsTerraformResource(x interface{}) *bool
```

###### `x`<sup>Required</sup> <a name="x" id="@cdktn/provider-random.password.Password.isTerraformResource.parameter.x"></a>

- *Type:* interface{}

---

##### `GenerateConfigForImport` <a name="GenerateConfigForImport" id="@cdktn/provider-random.password.Password.generateConfigForImport"></a>

```go
import "github.com/cdktn-io/cdktn-provider-random-go/random/v16/password"

password.Password_GenerateConfigForImport(scope Construct, importToId *string, importFromId *string, provider TerraformProvider) ImportableResource
```

Generates CDKTN code for importing a Password resource upon running "cdktn plan <stack-name>".

###### `scope`<sup>Required</sup> <a name="scope" id="@cdktn/provider-random.password.Password.generateConfigForImport.parameter.scope"></a>

- *Type:* github.com/aws/constructs-go/constructs/v10.Construct

The scope in which to define this construct.

---

###### `importToId`<sup>Required</sup> <a name="importToId" id="@cdktn/provider-random.password.Password.generateConfigForImport.parameter.importToId"></a>

- *Type:* *string

The construct id used in the generated config for the Password to import.

---

###### `importFromId`<sup>Required</sup> <a name="importFromId" id="@cdktn/provider-random.password.Password.generateConfigForImport.parameter.importFromId"></a>

- *Type:* *string

The id of the existing Password that should be imported.

Refer to the {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#import | import section} in the documentation of this resource for the id to use

---

###### `provider`<sup>Optional</sup> <a name="provider" id="@cdktn/provider-random.password.Password.generateConfigForImport.parameter.provider"></a>

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

? Optional instance of the provider where the Password to import is found.

---

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-random.password.Password.property.node">Node</a></code> | <code>github.com/aws/constructs-go/constructs/v10.Node</code> | The tree node. |
| <code><a href="#@cdktn/provider-random.password.Password.property.cdktfStack">CdktfStack</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.fqn">Fqn</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.friendlyUniqueId">FriendlyUniqueId</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.terraformMetaArguments">TerraformMetaArguments</a></code> | <code>*map[string]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.terraformResourceType">TerraformResourceType</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.terraformGeneratorMetadata">TerraformGeneratorMetadata</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.connection">Connection</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.dependsOn">DependsOn</a></code> | <code>*[]*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.provisioners">Provisioners</a></code> | <code>*[]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.bcryptHash">BcryptHash</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.id">Id</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.result">Result</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.keepersInput">KeepersInput</a></code> | <code>*map[string]*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.lengthInput">LengthInput</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.lowerInput">LowerInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.minLowerInput">MinLowerInput</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.minNumericInput">MinNumericInput</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.minSpecialInput">MinSpecialInput</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.minUpperInput">MinUpperInput</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.numberInput">NumberInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.numericInput">NumericInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.overrideSpecialInput">OverrideSpecialInput</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.specialInput">SpecialInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.upperInput">UpperInput</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.keepers">Keepers</a></code> | <code>*map[string]*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.length">Length</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.lower">Lower</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.minLower">MinLower</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.minNumeric">MinNumeric</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.minSpecial">MinSpecial</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.minUpper">MinUpper</a></code> | <code>*f64</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.number">Number</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.numeric">Numeric</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.overrideSpecial">OverrideSpecial</a></code> | <code>*string</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.special">Special</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.Password.property.upper">Upper</a></code> | <code>interface{}</code> | *No description.* |

---

##### `Node`<sup>Required</sup> <a name="Node" id="@cdktn/provider-random.password.Password.property.node"></a>

```go
func Node() Node
```

- *Type:* github.com/aws/constructs-go/constructs/v10.Node

The tree node.

---

##### `CdktfStack`<sup>Required</sup> <a name="CdktfStack" id="@cdktn/provider-random.password.Password.property.cdktfStack"></a>

```go
func CdktfStack() TerraformStack
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformStack

---

##### `Fqn`<sup>Required</sup> <a name="Fqn" id="@cdktn/provider-random.password.Password.property.fqn"></a>

```go
func Fqn() *string
```

- *Type:* *string

---

##### `FriendlyUniqueId`<sup>Required</sup> <a name="FriendlyUniqueId" id="@cdktn/provider-random.password.Password.property.friendlyUniqueId"></a>

```go
func FriendlyUniqueId() *string
```

- *Type:* *string

---

##### `TerraformMetaArguments`<sup>Required</sup> <a name="TerraformMetaArguments" id="@cdktn/provider-random.password.Password.property.terraformMetaArguments"></a>

```go
func TerraformMetaArguments() *map[string]interface{}
```

- *Type:* *map[string]interface{}

---

##### `TerraformResourceType`<sup>Required</sup> <a name="TerraformResourceType" id="@cdktn/provider-random.password.Password.property.terraformResourceType"></a>

```go
func TerraformResourceType() *string
```

- *Type:* *string

---

##### `TerraformGeneratorMetadata`<sup>Optional</sup> <a name="TerraformGeneratorMetadata" id="@cdktn/provider-random.password.Password.property.terraformGeneratorMetadata"></a>

```go
func TerraformGeneratorMetadata() TerraformProviderGeneratorMetadata
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProviderGeneratorMetadata

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-random.password.Password.property.connection"></a>

```go
func Connection() interface{}
```

- *Type:* interface{}

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-random.password.Password.property.count"></a>

```go
func Count() interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-random.password.Password.property.dependsOn"></a>

```go
func DependsOn() *[]*string
```

- *Type:* *[]*string

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-random.password.Password.property.forEach"></a>

```go
func ForEach() ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-random.password.Password.property.lifecycle"></a>

```go
func Lifecycle() TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-random.password.Password.property.provider"></a>

```go
func Provider() TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-random.password.Password.property.provisioners"></a>

```go
func Provisioners() *[]interface{}
```

- *Type:* *[]interface{}

---

##### `BcryptHash`<sup>Required</sup> <a name="BcryptHash" id="@cdktn/provider-random.password.Password.property.bcryptHash"></a>

```go
func BcryptHash() *string
```

- *Type:* *string

---

##### `Id`<sup>Required</sup> <a name="Id" id="@cdktn/provider-random.password.Password.property.id"></a>

```go
func Id() *string
```

- *Type:* *string

---

##### `Result`<sup>Required</sup> <a name="Result" id="@cdktn/provider-random.password.Password.property.result"></a>

```go
func Result() *string
```

- *Type:* *string

---

##### `KeepersInput`<sup>Optional</sup> <a name="KeepersInput" id="@cdktn/provider-random.password.Password.property.keepersInput"></a>

```go
func KeepersInput() *map[string]*string
```

- *Type:* *map[string]*string

---

##### `LengthInput`<sup>Optional</sup> <a name="LengthInput" id="@cdktn/provider-random.password.Password.property.lengthInput"></a>

```go
func LengthInput() *f64
```

- *Type:* *f64

---

##### `LowerInput`<sup>Optional</sup> <a name="LowerInput" id="@cdktn/provider-random.password.Password.property.lowerInput"></a>

```go
func LowerInput() interface{}
```

- *Type:* interface{}

---

##### `MinLowerInput`<sup>Optional</sup> <a name="MinLowerInput" id="@cdktn/provider-random.password.Password.property.minLowerInput"></a>

```go
func MinLowerInput() *f64
```

- *Type:* *f64

---

##### `MinNumericInput`<sup>Optional</sup> <a name="MinNumericInput" id="@cdktn/provider-random.password.Password.property.minNumericInput"></a>

```go
func MinNumericInput() *f64
```

- *Type:* *f64

---

##### `MinSpecialInput`<sup>Optional</sup> <a name="MinSpecialInput" id="@cdktn/provider-random.password.Password.property.minSpecialInput"></a>

```go
func MinSpecialInput() *f64
```

- *Type:* *f64

---

##### `MinUpperInput`<sup>Optional</sup> <a name="MinUpperInput" id="@cdktn/provider-random.password.Password.property.minUpperInput"></a>

```go
func MinUpperInput() *f64
```

- *Type:* *f64

---

##### `NumberInput`<sup>Optional</sup> <a name="NumberInput" id="@cdktn/provider-random.password.Password.property.numberInput"></a>

```go
func NumberInput() interface{}
```

- *Type:* interface{}

---

##### `NumericInput`<sup>Optional</sup> <a name="NumericInput" id="@cdktn/provider-random.password.Password.property.numericInput"></a>

```go
func NumericInput() interface{}
```

- *Type:* interface{}

---

##### `OverrideSpecialInput`<sup>Optional</sup> <a name="OverrideSpecialInput" id="@cdktn/provider-random.password.Password.property.overrideSpecialInput"></a>

```go
func OverrideSpecialInput() *string
```

- *Type:* *string

---

##### `SpecialInput`<sup>Optional</sup> <a name="SpecialInput" id="@cdktn/provider-random.password.Password.property.specialInput"></a>

```go
func SpecialInput() interface{}
```

- *Type:* interface{}

---

##### `UpperInput`<sup>Optional</sup> <a name="UpperInput" id="@cdktn/provider-random.password.Password.property.upperInput"></a>

```go
func UpperInput() interface{}
```

- *Type:* interface{}

---

##### `Keepers`<sup>Required</sup> <a name="Keepers" id="@cdktn/provider-random.password.Password.property.keepers"></a>

```go
func Keepers() *map[string]*string
```

- *Type:* *map[string]*string

---

##### `Length`<sup>Required</sup> <a name="Length" id="@cdktn/provider-random.password.Password.property.length"></a>

```go
func Length() *f64
```

- *Type:* *f64

---

##### `Lower`<sup>Required</sup> <a name="Lower" id="@cdktn/provider-random.password.Password.property.lower"></a>

```go
func Lower() interface{}
```

- *Type:* interface{}

---

##### `MinLower`<sup>Required</sup> <a name="MinLower" id="@cdktn/provider-random.password.Password.property.minLower"></a>

```go
func MinLower() *f64
```

- *Type:* *f64

---

##### `MinNumeric`<sup>Required</sup> <a name="MinNumeric" id="@cdktn/provider-random.password.Password.property.minNumeric"></a>

```go
func MinNumeric() *f64
```

- *Type:* *f64

---

##### `MinSpecial`<sup>Required</sup> <a name="MinSpecial" id="@cdktn/provider-random.password.Password.property.minSpecial"></a>

```go
func MinSpecial() *f64
```

- *Type:* *f64

---

##### `MinUpper`<sup>Required</sup> <a name="MinUpper" id="@cdktn/provider-random.password.Password.property.minUpper"></a>

```go
func MinUpper() *f64
```

- *Type:* *f64

---

##### `Number`<sup>Required</sup> <a name="Number" id="@cdktn/provider-random.password.Password.property.number"></a>

```go
func Number() interface{}
```

- *Type:* interface{}

---

##### `Numeric`<sup>Required</sup> <a name="Numeric" id="@cdktn/provider-random.password.Password.property.numeric"></a>

```go
func Numeric() interface{}
```

- *Type:* interface{}

---

##### `OverrideSpecial`<sup>Required</sup> <a name="OverrideSpecial" id="@cdktn/provider-random.password.Password.property.overrideSpecial"></a>

```go
func OverrideSpecial() *string
```

- *Type:* *string

---

##### `Special`<sup>Required</sup> <a name="Special" id="@cdktn/provider-random.password.Password.property.special"></a>

```go
func Special() interface{}
```

- *Type:* interface{}

---

##### `Upper`<sup>Required</sup> <a name="Upper" id="@cdktn/provider-random.password.Password.property.upper"></a>

```go
func Upper() interface{}
```

- *Type:* interface{}

---

#### Constants <a name="Constants" id="Constants"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-random.password.Password.property.tfResourceType">TfResourceType</a></code> | <code>*string</code> | *No description.* |

---

##### `TfResourceType`<sup>Required</sup> <a name="TfResourceType" id="@cdktn/provider-random.password.Password.property.tfResourceType"></a>

```go
func TfResourceType() *string
```

- *Type:* *string

---

## Structs <a name="Structs" id="Structs"></a>

### PasswordConfig <a name="PasswordConfig" id="@cdktn/provider-random.password.PasswordConfig"></a>

#### Initializer <a name="Initializer" id="@cdktn/provider-random.password.PasswordConfig.Initializer"></a>

```go
import "github.com/cdktn-io/cdktn-provider-random-go/random/v16/password"

&password.PasswordConfig {
	Connection: interface{},
	Count: interface{},
	DependsOn: *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable,
	ForEach: github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator,
	Lifecycle: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle,
	Provider: github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider,
	Provisioners: *[]interface{},
	Length: *f64,
	Keepers: *map[string]*string,
	Lower: interface{},
	MinLower: *f64,
	MinNumeric: *f64,
	MinSpecial: *f64,
	MinUpper: *f64,
	Number: interface{},
	Numeric: interface{},
	OverrideSpecial: *string,
	Special: interface{},
	Upper: interface{},
}
```

#### Properties <a name="Properties" id="Properties"></a>

| **Name** | **Type** | **Description** |
| --- | --- | --- |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.connection">Connection</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.count">Count</a></code> | <code>interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.dependsOn">DependsOn</a></code> | <code>*[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.forEach">ForEach</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.lifecycle">Lifecycle</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.provider">Provider</a></code> | <code>github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.provisioners">Provisioners</a></code> | <code>*[]interface{}</code> | *No description.* |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.length">Length</a></code> | <code>*f64</code> | The length of the password desired. |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.keepers">Keepers</a></code> | <code>*map[string]*string</code> | Arbitrary map of values that, when changed, will trigger recreation of resource. |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.lower">Lower</a></code> | <code>interface{}</code> | Include lowercase alphabet characters in the result. Default value is `true`. |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.minLower">MinLower</a></code> | <code>*f64</code> | Minimum number of lowercase alphabet characters in the result. Default value is `0`. |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.minNumeric">MinNumeric</a></code> | <code>*f64</code> | Minimum number of numeric characters in the result. Default value is `0`. |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.minSpecial">MinSpecial</a></code> | <code>*f64</code> | Minimum number of special characters in the result. Default value is `0`. |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.minUpper">MinUpper</a></code> | <code>*f64</code> | Minimum number of uppercase alphabet characters in the result. Default value is `0`. |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.number">Number</a></code> | <code>interface{}</code> | Include numeric characters in the result. |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.numeric">Numeric</a></code> | <code>interface{}</code> | Include numeric characters in the result. |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.overrideSpecial">OverrideSpecial</a></code> | <code>*string</code> | Supply your own list of special characters to use for password generation. |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.special">Special</a></code> | <code>interface{}</code> | Include special characters in the result. These are `!@#$%&*()-_=+[]{}<>:?`. Default value is `true`. |
| <code><a href="#@cdktn/provider-random.password.PasswordConfig.property.upper">Upper</a></code> | <code>interface{}</code> | Include uppercase alphabet characters in the result. Default value is `true`. |

---

##### `Connection`<sup>Optional</sup> <a name="Connection" id="@cdktn/provider-random.password.PasswordConfig.property.connection"></a>

```go
Connection interface{}
```

- *Type:* interface{}

---

##### `Count`<sup>Optional</sup> <a name="Count" id="@cdktn/provider-random.password.PasswordConfig.property.count"></a>

```go
Count interface{}
```

- *Type:* interface{}

---

##### `DependsOn`<sup>Optional</sup> <a name="DependsOn" id="@cdktn/provider-random.password.PasswordConfig.property.dependsOn"></a>

```go
DependsOn *[]ITerraformDependable
```

- *Type:* *[]github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformDependable

---

##### `ForEach`<sup>Optional</sup> <a name="ForEach" id="@cdktn/provider-random.password.PasswordConfig.property.forEach"></a>

```go
ForEach ITerraformIterator
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.ITerraformIterator

---

##### `Lifecycle`<sup>Optional</sup> <a name="Lifecycle" id="@cdktn/provider-random.password.PasswordConfig.property.lifecycle"></a>

```go
Lifecycle TerraformResourceLifecycle
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformResourceLifecycle

---

##### `Provider`<sup>Optional</sup> <a name="Provider" id="@cdktn/provider-random.password.PasswordConfig.property.provider"></a>

```go
Provider TerraformProvider
```

- *Type:* github.com/open-constructs/cdk-terrain-go/cdktn.TerraformProvider

---

##### `Provisioners`<sup>Optional</sup> <a name="Provisioners" id="@cdktn/provider-random.password.PasswordConfig.property.provisioners"></a>

```go
Provisioners *[]interface{}
```

- *Type:* *[]interface{}

---

##### `Length`<sup>Required</sup> <a name="Length" id="@cdktn/provider-random.password.PasswordConfig.property.length"></a>

```go
Length *f64
```

- *Type:* *f64

The length of the password desired.

The minimum value for length is 1 and, length must also be >= (`min_upper` + `min_lower` + `min_numeric` + `min_special`).

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#length | Password#length}

---

##### `Keepers`<sup>Optional</sup> <a name="Keepers" id="@cdktn/provider-random.password.PasswordConfig.property.keepers"></a>

```go
Keepers *map[string]*string
```

- *Type:* *map[string]*string

Arbitrary map of values that, when changed, will trigger recreation of resource.

See [the main provider documentation](../index.html) for more information.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#keepers | Password#keepers}

---

##### `Lower`<sup>Optional</sup> <a name="Lower" id="@cdktn/provider-random.password.PasswordConfig.property.lower"></a>

```go
Lower interface{}
```

- *Type:* interface{}

Include lowercase alphabet characters in the result. Default value is `true`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#lower | Password#lower}

---

##### `MinLower`<sup>Optional</sup> <a name="MinLower" id="@cdktn/provider-random.password.PasswordConfig.property.minLower"></a>

```go
MinLower *f64
```

- *Type:* *f64

Minimum number of lowercase alphabet characters in the result. Default value is `0`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#min_lower | Password#min_lower}

---

##### `MinNumeric`<sup>Optional</sup> <a name="MinNumeric" id="@cdktn/provider-random.password.PasswordConfig.property.minNumeric"></a>

```go
MinNumeric *f64
```

- *Type:* *f64

Minimum number of numeric characters in the result. Default value is `0`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#min_numeric | Password#min_numeric}

---

##### `MinSpecial`<sup>Optional</sup> <a name="MinSpecial" id="@cdktn/provider-random.password.PasswordConfig.property.minSpecial"></a>

```go
MinSpecial *f64
```

- *Type:* *f64

Minimum number of special characters in the result. Default value is `0`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#min_special | Password#min_special}

---

##### `MinUpper`<sup>Optional</sup> <a name="MinUpper" id="@cdktn/provider-random.password.PasswordConfig.property.minUpper"></a>

```go
MinUpper *f64
```

- *Type:* *f64

Minimum number of uppercase alphabet characters in the result. Default value is `0`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#min_upper | Password#min_upper}

---

##### `Number`<sup>Optional</sup> <a name="Number" id="@cdktn/provider-random.password.PasswordConfig.property.number"></a>

```go
Number interface{}
```

- *Type:* interface{}

Include numeric characters in the result.

Default value is `true`. If `number`, `upper`, `lower`, and `special` are all configured, at least one of them must be set to `true`. **NOTE**: This is deprecated, use `numeric` instead.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#number | Password#number}

---

##### `Numeric`<sup>Optional</sup> <a name="Numeric" id="@cdktn/provider-random.password.PasswordConfig.property.numeric"></a>

```go
Numeric interface{}
```

- *Type:* interface{}

Include numeric characters in the result.

Default value is `true`. If `numeric`, `upper`, `lower`, and `special` are all configured, at least one of them must be set to `true`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#numeric | Password#numeric}

---

##### `OverrideSpecial`<sup>Optional</sup> <a name="OverrideSpecial" id="@cdktn/provider-random.password.PasswordConfig.property.overrideSpecial"></a>

```go
OverrideSpecial *string
```

- *Type:* *string

Supply your own list of special characters to use for password generation.

This overrides the default character list in the special argument.  The `special` argument must still be set to true for any overwritten characters to be used in generation.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#override_special | Password#override_special}

---

##### `Special`<sup>Optional</sup> <a name="Special" id="@cdktn/provider-random.password.PasswordConfig.property.special"></a>

```go
Special interface{}
```

- *Type:* interface{}

Include special characters in the result. These are `!@#$%&*()-_=+[]{}<>:?`. Default value is `true`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#special | Password#special}

---

##### `Upper`<sup>Optional</sup> <a name="Upper" id="@cdktn/provider-random.password.PasswordConfig.property.upper"></a>

```go
Upper interface{}
```

- *Type:* interface{}

Include uppercase alphabet characters in the result. Default value is `true`.

Docs at Terraform Registry: {@link https://registry.terraform.io/providers/hashicorp/random/3.9.1/docs/resources/password#upper | Password#upper}

---



