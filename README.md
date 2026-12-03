# ExpNo:10 Implementation of Classical Planning Algorithm

Name: Mohamed Sameem

Reg no: 212225040242

# Algorithm or Steps Involved:
<ol>
  <li>Define the initial state</li>
  <li>Define the goal state</li>
  <li>Define the actions</li>
  <li>Find a <b>plan</b> to reach the goal state</li>
  <li>Print the plan</li>
</ol>

# Example - 1
```
initial_state = {'X': 'Table', 'Y': 'Table'}
goal_state = {'X': 'Y', 'Y': 'Table'}

actions = {
    'move_X_to_Y': {'precondition': {'X': 'Table', 'Y': 'Table'}, 'effect': {'X': 'Y'}},
    'move_Y_to_Table': {'precondition': {'X': 'Table', 'Y': 'Y'}, 'effect': {'Y': 'Table'}}
}

plan = find_plan(initial_state, goal_state, actions)
print(plan)
```
# Output:
```
['move_X_to_Y']
```
# Example - 2
```
initial_state = {'P': 'Table', 'Q': 'Table', 'R': 'Table'}
goal_state = {'P': 'Q', 'Q': 'R', 'R': 'Table'}

actions = {
    'move_P_to_Q': {'precondition': {'P': 'Table', 'Q': 'Table'}, 'effect': {'P': 'Q'}},
    'move_Q_to_R': {'precondition': {'P': 'Q', 'Q': 'Table', 'R': 'Table'}, 'effect': {'Q': 'R'}},
    'move_R_to_Table': {'precondition': {'P': 'Q', 'Q': 'R', 'R': 'R'}, 'effect': {'R': 'Table'}}
}

plan = find_plan(initial_state, goal_state, actions)
print(plan)
```
# Output:
```
['move_P_to_Q', 'move_Q_to_R']
```

# Please Prepare Solution or Definition For the method find_plan(initial_state, goal_state, actions)
<h3>You Can use any of the searching Strategies for planning and executing a sequence of actions.<br> You can also look in to the Code given in the Repository.</h3>


# Program :

```

from collections import deque

# Check whether the current state matches the goal state
def is_goal_state(current_state, goal_state):
    return current_state == goal_state


# Check whether an action's preconditions are satisfied
def is_applicable(current_state, precondition):
    return all(
        current_state.get(key) == value
        for key, value in precondition.items()
    )


# Apply an action and generate a new state
def apply_action(current_state, action_effect):
    new_state = current_state.copy()
    new_state.update(action_effect)
    return new_state


# Find a plan using Breadth-First Search
def find_plan(initial_state, goal_state, actions):

    queue = deque([(initial_state.copy(), [])])

    visited_states = {frozenset(initial_state.items())}

    while queue:

        current_state, partial_plan = queue.popleft()

        # Check whether goal is reached
        if is_goal_state(current_state, goal_state):
            return partial_plan

        # Explore all possible actions
        for action_name, action_details in actions.items():

            if is_applicable(
                current_state,
                action_details['precondition']
            ):

                next_state = apply_action(
                    current_state,
                    action_details['effect']
                )

                state_key = frozenset(next_state.items())

                if state_key not in visited_states:

                    visited_states.add(state_key)

                    queue.append((
                        next_state,
                        partial_plan + [action_name]
                    ))

    print("No plan exists.")
    return None


# -----------------------------
# Example 1
# -----------------------------

initial_state = {
    'X': 'Table',
    'Y': 'Table'
}

goal_state = {
    'X': 'Y',
    'Y': 'Table'
}

actions = {
    'move_X_to_Y': {
        'precondition': {
            'X': 'Table',
            'Y': 'Table'
        },
        'effect': {
            'X': 'Y'
        }
    },

    'move_Y_to_Table': {
        'precondition': {
            'X': 'Table',
            'Y': 'Y'
        },
        'effect': {
            'Y': 'Table'
        }
    }
}

plan = find_plan(initial_state, goal_state, actions)

print("Example 1:")
print("Plan:", plan)


# -----------------------------
# Example 2
# -----------------------------

initial_state = {
    'P': 'Table',
    'Q': 'Table',
    'R': 'Table'
}

goal_state = {
    'P': 'Q',
    'Q': 'R',
    'R': 'Table'
}

actions = {
    'move_P_to_Q': {
        'precondition': {
            'P': 'Table',
            'Q': 'Table'
        },
        'effect': {
            'P': 'Q'
        }
    },

    'move_Q_to_R': {
        'precondition': {
            'P': 'Q',
            'Q': 'Table',
            'R': 'Table'
        },
        'effect': {
            'Q': 'R'
        }
    },

    'move_R_to_Table': {
        'precondition': {
            'P': 'Q',
            'Q': 'R',
            'R': 'R'
        },
        'effect': {
            'R': 'Table'
        }
    }
}

plan = find_plan(initial_state, goal_state, actions)

print("\nExample 2:")
print("Plan:", plan)
```

# Output :
<img width="560" height="280" alt="Output" src="output.png" />

# Result :
Thus the program has bee executed successfully.
