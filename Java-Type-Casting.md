
### Widening Casting(Implicit)
      byte => short => int => long => float => double
### Narrowing Casting(Explicitly done)
     double => float => long => int => shot => byte

# **Java Convert String to int examples**

## Integer.parseInt(String)

String str3="1234";
int num3 = Integer.parseInt(str3);
The value of num3 would be 1234.

String str="-1234";
int num = Integer.parseInt(str);
The value of num would be -1234

String str="1122ab";
int num = Integer.valueOf(str);
This would throw **NumberFormatException**

## Integer.valueOf(String)
String str="1122";
int num = Integer.valueOf(str);
The value of num would be 1122.

String str="-1122";
int num = Integer.valueOf(str);
Value of num would be -1122.

# **Java Convert String to long examples**
### Long.parseLong(String)
### Long.valueOf(String)

# **Java Convert String to Double examples**
### Double.parseDouble(String)
### Double.valueOf(String)

# **Java – int to String conversion**
### Integer.toString()
### String.valueOf()

# **Java – long to String conversion**
### String.valueOf(long l)
### Long.toString(long l)

# **Java – boolean to String conversion**
### String.valueOf(boolean b)
### Boolean.toString(boolean b)

# **Java – String to ArrayList conversion**
String num = "22,33,44,55,66,77";
String str[] = num.split(",");
        
List<String> al = new ArrayList<String>();
al = Arrays.asList(str);