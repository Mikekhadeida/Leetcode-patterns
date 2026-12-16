class Solution {
    public int[] asteroidCollision(int[] asteroids) {

        // Store surviving asteroids
        Stack<Integer> stack = new Stack<>();

        for(int i = 0; i < asteroids.length; i++){

            // Original asteroid with its direction
            int incoming = asteroids[i];

            // Absolute size for comparison
            int size = Math.abs(asteroids[i]);

            // Assume incoming asteroid is alive
            boolean incomingAlive = true;

            // Collision occurs when:
            // 1. Stack is not empty
            // 2. Top asteroid is moving right
            // 3. Incoming asteroid is moving left
            while(!stack.empty() && stack.peek() > 0
                  && incoming < 0){

                // Incoming asteroid is bigger
                if(stack.peek() < size){
                    stack.pop();
                }

                // Both asteroids have equal size
                else if(stack.peek() == size){
                    stack.pop();
                    incomingAlive = false;
                    break;
                }

                // Incoming asteroid is smaller
                else{
                    incomingAlive = false;
                    break;
                }
            }

            // Store incoming asteroid if it survived
            if(incomingAlive){
                stack.push(incoming);
            }

        } // End of asteroid for loop

        // Create an array for surviving asteroids
        int[] result = new int[stack.size()];

        // Copy stack elements into the array
        for(int i = 0; i < stack.size(); i++){
            result[i] = stack.get(i);
        }

        return result;
    }
}

## Complexity -- Asteroid Collision (735)

**Time Complexity: O(n)**
-  Time Complexity: Amortized O(1) per call
- Each request is added once and removed at most once.

**Space Complexity: O(n)**
- The queue can hold up to n requests at once.
- Under the problem's constraints, at most 3001 requests. 

