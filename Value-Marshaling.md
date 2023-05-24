# Value Marshaling
Value marshaling is the process of transforming values when they need to be exchanged between managed code (.NET) and native code (Lua).

## `LuaMarshaler`
Quoting [Lua manual](https://www.lua.org/manual/5.4/manual.html#2.1):
> Lua is a dynamically typed language. This means that variables do not have types; only values do. There are no type definitions in the language. All values carry their own type.

This means that when, for example, we want to set a global variable to a specific value from .NET our only concern is what Lua type our value should use. In Laylua value marshaling is supported very well through the `LuaMarshaler` type. Although the marshaler instance is exposed via `Lua.Marshaler`, accessing it will most likely not have a use case in your code as its functionality is already exposed through other means, such as `Lua.Evaluate<T>()` or `Lua.Stack.PushValue<T>()`.

<details>
<summary> Default .NET → Lua marshaling rules </summary>

<table>
    <caption> Primitive Types </caption>
    <thead>
        <tr>
            <th> C# Keyword </th>
            <th> .NET Type </th>
            <th> Lua Type </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td> <code>bool</code> </td>
            <td> <code>System.Boolean</code></td>
            <td> <i>boolean</i> </td>
        </tr>
        <tr>
            <td> <code>nint</code>/<code>nuint</code> </td>
            <td> <code>System.IntPtr</code>/<code>System.UIntPtr</code> </td>
            <td> <i>light userdata</i> </td>
        </tr>
        <tr>
            <td> <code>sbyte</code>/<code>byte</code> </td>
            <td> <code>System.SByte</code>/<code>System.Byte</code> </td>
            <td rowspan=4> <i>integer</i><a href="#marshaling-integer-fn"><sup>1</sup></a> </td>
        </tr>
        <tr>
            <td> <code>short</code>/<code>ushort</code> </td>
            <td> <code>System.Int16</code>/<code>System.UInt16</code> </td>
        </tr>
        <tr>
            <td> <code>int</code>/<code>uint</code> </td>
            <td> <code>System.Int32</code>/<code>System.UInt32</code> </td>
        </tr>
        <tr>
            <td> <code>long</code>/<code>ulong</code><a href="#marshaling-ulong-fn"><sup>2</sup></a> </td>
            <td> <code>System.Int64</code>/<code>System.UInt64</code> </td>
        </tr>
        <tr>
            <td> <code>float</code> </td>
            <td> <code>System.Single</code></td>
            <td rowspan=3> <i>number</i> </td>
        </tr>
        <tr>
            <td> <code>double</code> </td>
            <td> <code>System.Double</code></td>
        </tr>
        <tr>
            <td> <code>decimal</code> </td>
            <td> <code>System.Decimal</code></td>
        </tr>
        <tr>
            <td> <code>string</code> </td>
            <td> <code>System.String</code></td>
            <td rowspan=2> <i>string</i> </td>
        </tr>
        <tr>
            <td> <code>char</code> </td>
            <td> <code>System.Char</code></td>
        </tr>
    </tbody>
</table>

<p>
    <a id="marshaling-integer-fn"></a>
    <sup>1</sup> <i>integer</i> is a subtype of the <i>number</i> type in Lua.
</p>
<p>
    <a id="marshaling-ulong-fn"></a>
    <sup>2</sup> <code>ulong</code> (<code>System.UInt64</code>) is marshaled as a 64-bit signed integer in this scenario. As a result, the value in Lua may differ from the value in .NET. However, when marshaled back to .NET, it will yield the correct value.
</p>
<hr>
<table>
    <caption> Other Types </caption>
    <thead>
        <tr>
            <th> .NET Type </th>
            <th> Lua Type </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td> <code>System.ReadOnlyMemory&lt;char&gt;</code> </td>
            <td> <i>string</i> </td>
        </tr>
         <tr>
            <td> <code>System.Delegate</code><a href="#marshaling-delegate-fn"><sup>1</sup></a> </td>
            <td> <i>function</i> </td>
        </tr>
         <tr>
            <td> <code>System.Collections.IEnumerable</code><a href="#marshaling-enumerable-fn"><sup>2</sup></a> </td>
            <td> <i>table</i> </td>
        </tr>
         <tr>
            <td> <code>System.IConvertible</code> </td>
            <td> matching type from the primitives table </td>
        </tr>
    </tbody>
</table>
<p>
    <a id="marshaling-delegate-fn"></a>
    <sup>1</sup> All delegates are marshaled using the delegate userdata descriptor. It creates high-performance invokers that support marshaling of both the arguments for the delegate parameters and the return value.

Example:

```cs
lua.SetGlobal("int", (int value) => value);

var result = lua.Evaluate<int>("return int(42)");
Console.WriteLine(result); // 42
```
</p>
<p>
    <a id="marshaling-enumerable-fn"></a>
    <sup>2</sup> All enumerables are marshaled as <i>tables</i>. Each item within the enumerable is marshaled individually as if it were a single value. This recursive marshaling process supports enumerables of enumerables. For enumerables containing key-value pairs, such as <code>IEnumerable&lt;KeyValuePair&lt;T1, T2&gt;&gt;</code> or <code>IDictionary</code>, the marshaler sets the table key to the key from the pair and the table value to the value from the pair.

Example:

```cs
lua.SetGlobal("ints", new int[] { 1, 2, 3 });

using (var table = lua.Evaluate<LuaTable>("return ints")!)
{
    Console.WriteLine(string.Join(", ", table.ToArray())); // 1, 2, 3
}
```
</p>
<hr>
<table>
    <caption> Special Types </caption>
    <thead>
        <tr>
            <th> .NET Type </th>
            <th> Behavior </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td> <code>Laylua.LuaStackValue</code> </td>
            <td> the value of the stack value is used </td>
        </tr>
        <tr>
            <td> <code>Laylua.LuaReference</code> </td>
            <td> the referenced object is used </td>
        </tr>
    </tbody>
</table>
<hr>

When the .NET object is none of these types the marshaler checks for a userdata descriptor. If one exists, then the object is marshaled as full userdata using that descriptor.

Example:
```cs
using (var lua = new Lua())
{
    lua.Marshaler.UserDataDescriptorProvider.SetDescriptor(typeof(MyClass), new MyClassUserDataDecriptor());
    
    lua.SetGlobal("myclass", new MyClass());
    
    lua.Execute("myclass.text = 'Hello, World!'");
    
    var result = lua.Evaluate<string>("return myclass.text");
    Console.WriteLine(result); // Hello, World!
}
```
<blockquote>
<details>
<summary> Remaining Code </summary>

> Note how both `Index` and `NewIndex` in the descriptor are checking whether the key is a string. This is necessary because in Lua using `myclass.key` is just a shorthand notation for `myclass['key']`. In other words, Lua allows indexing with various types of values.
```cs
public class MyClass
{
    public string? Text { get; set; }
}
```
```cs
public class MyClassUserDataDecriptor : CallbackBasedUserDataDescriptor
{
    public override string MetatableName => nameof(MyClass);

    // Specifies which callbacks the descriptor supports
    public override CallbackUserDataDescriptorFlags Flags
    {
        get
        {
            // Supports both getting and setting properties;
            return CallbackUserDataDescriptorFlags.Index | CallbackUserDataDescriptorFlags.NewIndex;
        }
    }

    public override int Index(Lua lua, LuaStackValue userData, LuaStackValue key)
    {
        var instance = userData.GetValue<MyClass>()!;

        // Check for `myclass.key`:
        if (key.Type == LuaType.String)
        {
            // This could be done with Reflection, for example:
            switch (key.GetValue<string>())
            {
                case "text":
                {
                    lua.Stack.Push(instance.Text);
                    return 1; // The amount of values returned, i.e. the amount of values we pushed onto the stack.
                }
            }
        }

        return 0;
    }

    public override int NewIndex(Lua lua, LuaStackValue userData, LuaStackValue key, LuaStackValue value)
    {
        var instance = userData.GetValue<MyClass>()!;

        // Check for `myclass.key = value`:
        if (key.Type == LuaType.String)
        {
            // This could be done with Reflection, for example:
            switch (key.GetValue<string>())
            {
                case "text":
                {
                    if (!value.TryGetValue<string>(out var stringValue))
                        lua.RaiseArgumentTypeError(value.Index, "string");

                    instance.Text = stringValue;
                    return 1; // The amount of values returned, i.e. the amount of values we pushed onto the stack.
                }
            }
        }

        return 0;
    }
}
```
</details>
</blockquote>

</details>
<details>
<summary> Default Lua → .NET marshaling rules </summary>

<table>
    <caption> Primitive Types </caption>
    <thead>
        <tr>
            <th> Lua Type </th>
            <th> C# Keyword </th>
            <th> .NET Type </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=2> <i>boolean</i> </td>
            <td> <code>bool</code> </td>
            <td> <code>System.Boolean</code></td>
        </tr>
        <tr>
            <td> <code>string</code> </td>
            <td> <code>System.String</code></td>
        </tr>
        <tr>
            <td> <i>light userdata</i> </td>
            <td> <code>nint</code>/<code>nuint</code> </td>
            <td> <code>System.IntPtr</code>/<code>System.UIntPtr</code> </td>
        </tr>
        <tr>
            <td rowspan=8> <i>number</i> </td>
            <td> <code>sbyte</code>/<code>byte</code> </td>
            <td> <code>System.SByte</code>/<code>System.Byte</code> </td>
        </tr>
        <tr>
            <td> <code>short</code>/<code>ushort</code> </td>
            <td> <code>System.Int16</code>/<code>System.UInt16</code> </td>
        </tr>
        <tr>
            <td> <code>int</code>/<code>uint</code> </td>
            <td> <code>System.Int32</code>/<code>System.UInt32</code> </td>
        </tr>
        <tr>
            <td> <code>long</code>/<code>ulong</code> </td>
            <td> <code>System.Int64</code>/<code>System.UInt64</code> </td>
        </tr>
        <tr>
            <td> <code>float</code> </td>
            <td> <code>System.Single</code></td>
        </tr>
        <tr>
            <td> <code>double</code> </td>
            <td> <code>System.Double</code></td>
        </tr>
        <tr>
            <td> <code>decimal</code> </td>
            <td> <code>System.Decimal</code></td>
        </tr>
        <tr>
            <td> <code>string</code> </td>
            <td> <code>System.String</code></td>
        </tr>
        <tr>
            <td rowspan=8> <i>string</i> </td>
            <td> <code>string</code> </td>
            <td> <code>System.String</code></td>
        </tr>
        <tr>
            <td> <code>sbyte</code>/<code>byte</code> </td>
            <td> <code>System.SByte</code>/<code>System.Byte</code> </td>
        </tr>
        <tr>
            <td> <code>short</code>/<code>ushort</code> </td>
            <td> <code>System.Int16</code>/<code>System.UInt16</code> </td>
        </tr>
        <tr>
            <td> <code>int</code>/<code>uint</code> </td>
            <td> <code>System.Int32</code>/<code>System.UInt32</code> </td>
        </tr>
        <tr>
            <td> <code>long</code>/<code>ulong</code> </td>
            <td> <code>System.Int64</code>/<code>System.UInt64</code> </td>
        </tr>
        <tr>
            <td> <code>float</code> </td>
            <td> <code>System.Single</code></td>
        </tr>
        <tr>
            <td> <code>double</code> </td>
            <td> <code>System.Double</code></td>
        </tr>
        <tr>
            <td> <code>decimal</code> </td>
            <td> <code>System.Decimal</code></td>
        </tr>
    </tbody>
</table>
<hr>
<table>
    <caption> Other Types </caption>
    <thead>
        <tr>
            <th> Lua Type </th>
            <th> .NET Type </th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td> <i>string</i> </td>
            <td> <code>Laylua.Moon.LuaString</code><a href="#marshaling-luastring-fn"><sup>1</sup></a> </td>
        </tr>
         <tr>
            <td> <i>table</i> </td>
            <td> <code>Laylua.LuaTable</code><a href="#marshaling-luareference-fn"><sup>2</sup></a> </td>
        </tr>
         <tr>
            <td> <i>function</i> </td>
            <td> <code>Laylua.LuaFunction</code><a href="#marshaling-luareference-fn"><sup>2</sup></a> </td>
        </tr>
         <tr>
            <td> <i>full userdata</i> </td>
            <td> <code>Laylua.LuaUserData</code><a href="#marshaling-luareference-fn"><sup>2</sup></a> </td>
        </tr>
         <tr>
            <td> <i>thread</i> </td>
            <td> <code>Laylua.LuaThread</code><a href="#marshaling-luareference-fn"><sup>2</sup></a> </td>
        </tr>
    </tbody>
</table>
<p>
    <a id="marshaling-luastring-fn"></a>
    <sup>1</sup> <code>Laylua.Moon.LuaString</code> is an unsafe structure representing a pointer to a Lua C string and its length. It can be used to avoid allocatating a new string instance. However, it requires careful handling, as explained in <a href="https://www.lua.org/manual/5.4/manual.html#4.1.3">Lua manual</a>.
</p>
<p>
    <a id="marshaling-luareference-fn"></a>
    <sup>2</sup> Quoting <a href="https://www.lua.org/manual/5.4/manual.html#2.1">Lua manual</a>:
    <blockquote>
    Tables, functions, threads, and (full) userdata values are objects: variables do not actually contain these values, only references to them. Assignment, parameter passing, and function returns always manipulate references to such values; these operations do not imply any kind of copy.
    </blockquote>
    Laylua follows the same principal and marshals <i>tables</i>, <i>functions</i>, <i>full userdata</i>, and <i>threads</i> as the types specified in the table. All these types share the base type <code>Laylua.LuaReference</code> which represents the reference to the object within the Lua registry. The <code>LuaReference</code> implements the <code>IDisposable</code> interface and when disposed releases the reference to the object within Lua. The object itself becomes eligible for garbage collection when neither you nor Lua have any remaining references to it.
</p>
<hr>

No matter the Lua type, you can get the value as `object` (`System.Object`). This is useful for debugging purposes or for writing simple but flexible code. This does have the issue of possibly leaking Lua references, downgrading the performance of the application. You can use the various `LuaReference.Dispose()` overloads to dispose of any `LuaReference` instances masked as `object`s.

With this in mind, it is recommended that you use generic overloads when possible as that prevents the boxing of value types.
</details>