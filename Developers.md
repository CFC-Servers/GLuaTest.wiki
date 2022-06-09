# Extensions
Are you interested in writing an extension for GLuaTest? That's great!

Please remember you can always reach out for help, even for simple questions.


GLuaTest exposes the following Hooks:

<br>

### `GLuaTest_CreateExpect`
This hook is called when a new `expect` object is created.

You can modify the given table in any way you'd like, and it'll be exposed inside of the tests cases.

#### Parameters
 - **`subject`**: The subject of the expectation. (The value passed into `expect( )` in the test case)
 - **`expect`**: The created `expect` table

#### Example
Let's use the `CreateExpect` hook to add a new expectation.

```lua
hook.Add( "GLuaTest_CreateExpect", "Add_GTE", function( subject, expect )
    local to = expect.to
    local expected = to.expected

    function to.beGreaterThanOrEqualTo( comparison )
        if subject < comparison then
            expected( "to be greater than or equal to '%s'", comparison )
        end
    end
end )
```

### `GLuaTest_RunTestFiles`
This hook is called after the test files have been found, configured, and prepared. They will be run immediately after this hook.

#### Parameters
 - **`testFiles`** A sequential table of Test Files (description below)

A **Test File** looks like this:
| Key             | Type     | Description                                                                           |
|-----------------|----------|---------------------------------------------------------------------------------------|
| **`fileName`**  | `string` | The test filename (not path)                                                          |
| **`groupName`** | `string` | The `groupName` key set in the test file (can be `nil`)                               |
| **`cases`**     | `table`  | A sequential table of test cases (the contents of the `cases` key in the test file)   |
| **`project`**   | `string` | The name of the directory under the `tests/` directory that this test file is located |

#### Example
In this example, we'll add a new feature that allows users to mark a test file as "skipped" and exclude it from being automatically run.

```lua
hook.Add( "GLuaTest_RunTestFiles", "Add_Skipped", function( testFiles )
    for i = #testFiles, 1, -1, do
        local testFile = testFiles[i]

        if testFile.skip == true then
            table.remove( testFiles, i )
        end
    end
end )