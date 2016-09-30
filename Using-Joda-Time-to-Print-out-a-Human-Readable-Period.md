**Code**
	package com.bush.joda;

	import org.joda.time.Period;
	import org.joda.time.format.PeriodFormat;

	import static java.lang.System.out;

	public class HumanReadablePeriod {
		public static void main(String[] args) {
			out.println(PeriodFormat.getDefault().print(new Period(5872346L)));
		}
	}

**Output**

    1 hour, 37 minutes, 52 seconds and 346 milliseconds
