_**# Đổi ICON của keyboard ReactNative**_

Update for 2019 - RN 0.57 changed the key from "Go" to "go"

you should use returnKeyType property to determine how the return key should look

Example:

 <TextInput style={{height:40}} 
       placeholder="Input"
       placeholderTextColor="#DCDCDC"
       returnKeyType="go"
 /> 

Update 2019: Using version react-native 0.57 the accepted answer is no longer valid as "Go" is not one of the accepted values, use "go" without capitalisation instead

Actual react-native 0.57 contract states the following enums:

    /**
     * enum('default', 'go', 'google', 'join', 'next', 'route', 'search', 'send', 'yahoo', 'done', 'emergency-call')
     * Determines how the return key should look.
     */
    returnKeyType?: ReturnKeyTypeOptions;


**************************

if anyone has this problem, setting autoCorrect=false and keyboardType="visible-password" hides the suggestions in android

**************************

{ fontWeight: '100' }, // Thin
{ fontWeight: '200' }, // Ultra Light
{ fontWeight: '300' }, // Light
{ fontWeight: '400' }, // Regular
{ fontWeight: '500' }, // Medium
{ fontWeight: '600' }, // Semibold
{ fontWeight: '700' }, // Bold
{ fontWeight: '800' }, // Heavy
{ fontWeight: '900' }, // Black

**************************



