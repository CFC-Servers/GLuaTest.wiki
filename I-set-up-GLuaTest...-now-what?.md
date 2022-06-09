## Intro
Nice! It's great that you're taking steps to make your code more robust and reliable.

You know how to use the tool, but now you're wondering how to actually _apply_ that knowledge.

Don't worry, this is a very common hurdle that people are faced with.

_(FYI: I'd be happy to help you directly with your project. I can help find good parts of the code to test, and help you write your first tests (seriously! [add me](https://steamcommunity.com/id/Phatso727/)).)_

I think practical examples are the best way to explain this step. 

For this exercise, let's write some test cases for Wiremod!

<br>

## Case 1
The lowest-hanging fruit in automated testing are simple functions that take an input and produce an output.

Wiremod's WireLib has a lot of functions that fit this description. In this example, we'll be testing the `nicenumber.nicetime` function.

Here's what it looks like:
```lua
-------------------------
-- nicetime
-------------------------
local times = {
	{ "y", 31556926 }, -- years
	{ "mon", 2629743.83 }, -- months
	{ "w", 604800 }, -- weeks
	{ "d", 86400 }, -- days
	{ "h", 3600 }, -- hours
	{ "m", 60 }, -- minutes
	{ "s", 1 }, -- seconds
}
function nicenumber.nicetime( n )
	n = math.abs( n )

	if n == 0 then return "0s" end

	local prev_name = ""
	local prev_val = 0
	for i=1,#times do
		local name = times[i][1]
		local num = times[i][2]

		local temp = floor(n / num)
		if temp > 0 or prev_name ~= "" then
			if prev_name ~= "" then
				return prev_val .. prev_name .. " " .. temp .. name
			else
				prev_name = name
				prev_val = temp
				n = n % num
			end
		end
	end

	if prev_name ~= "" then
		return prev_val .. prev_name
	else
		return "0s"
	end
end
```

This function takes a number of seconds, and produces a more legible time string. For example, if we passed in `5`, it would return `5s`.

We want to test this function so that, no matter what we change in the addon, we can be 100% sure that this function is always returning the right output. So if you ever see a time string that's wrong, you can safely rule out the `nicetime` function - saving you valuable debugging time!

Another benefit is if someone makes a change that inadvertently breaks this function, we'll know about it in the PR before we ever merge the code. The best way to fix errors is to not have any errors 😎.

So, first things first, let's set up the base of our test:
```lua
-- lua/tests/wire/nicetime.lua

return {
    groupName = "nicetime",
    cases = {
        {
            name = "Should return the correct string times",
            func = function()
            end
        }
    }
}
```

Okay, now we're ready to start actually testing.

For this test, we're going to include all of our `expect` calls in a single `case`. You can split them into their own tests if you'd like - that'd work just as well.

So, let's write our first expectation:
```lua
return {
    groupName = "nicetime",
    cases = {
        {
            name = "Should return the correct string times",
            func = function()
                local nicetime = WireLib.nicenumber.nicetime

                expect( nicetime( 5 ) ).to.equal( "5s" )
            end
        }
    }
}
```

Nice! This passes. `nicetime` returned the correct output.
```ansi
[GLuaTest] PASS [Should return the correct string times]
```

From here, I'm going to create a table of inputs and manually calculate their outputs _(we don't want to ask the function to do this, because we're testing the function! if it gave us the wrong output now, our tests would pass even when the output is wrong!)_.

I'm trying to create a varied set of inputs. Hours, seconds, years, and combinations thereof. That way we can be confident that the function doesn't have any unexpected edge cases.

I'll save you the process of calculating these. Here's what I came up with:
| Input      | Output  | Note                                                    |
|------------|---------|---------------------------------------------------------|
| 5          | 5s      |                                                         |
| 60         | 1m 0s   |                                                         |
| 61         | 1m 1s   |                                                         |
| 3600       | 1h 0m   | One hour                                                |
| 86400      | 1d 0h   | One day                                                 |
| 604800     | 1w 0d   | One week                                                |
| 604801     | 1w 0d   | One week plus a second (should produce the same output) |
| 2629743.83 | 1mon 0w | One Month                                               |
| 31556926   | 1y 0mon | One year                                                |

I tried to make it produce at least one of each time type. I also added a few curveballs (i.e. adding 1 second to the one-week timestamp should show the same output).

Okay, now all we have to do is write the expectations for these:
```lua
return {
    groupName = "nicetime",
    cases = {
        {
            name = "Should return the correct string times",
            func = function()
                local nicetime = WireLib.nicenumber.nicetime

                expect( nicetime( 5 ) ).to.equal( "5s" )
                expect( nicetime( 60 ) ).to.equal( "1m 0s" )
                expect( nicetime( 61 ) ).to.equal( "1m 1s" )
                expect( nicetime( 3600 ) ).to.equal( "1h 0m" )
                expect( nicetime( 86400 ) ).to.equal( "1d 0h" )
                expect( nicetime( 604800 ) ).to.equal( "1w 0d" )
                expect( nicetime( 604801 ) ).to.equal( "1w 0d" )
                expect( nicetime( 2629743.83 ) ).to.equal( "1mon 0w" )
                expect( nicetime( 31556926 ) ).to.equal( "1y 0mon" )
            end
        }
    }
}
```

Badabing - that was easy:
```ansi
[GLuaTest] PASS [Should return the correct string times]
```


That's it for this example. Hopefully after following this demonstration, you have a better understanding of:
 - How to find code to test
 - The benefits of testing simple functions
 - How to set up the test
 - How to actually test the code

Please reach out if you have any more questions!

